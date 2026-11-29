# ITKHRportal GitOps

[Complete deployment and architecture guide](DEPLOYMENT-GUIDE.md)

[Application flow and connectivity guide](APPLICATION-FLOW.md)

These manifests are a starting template, not a deployed environment. Argo CD
manages separate frontend, backend, and EVA applications. The frontend is
exposed directly through a LoadBalancer; an Ingress controller is not required.

**HTTP demo only:** Login credentials and HR data travel unencrypted over
HTTP. Do not use real data or deploy this configuration in production. For
production, use HTTPS and secure cookies; remove the insecure-cookie opt-in.

## Traffic

The browser uses `http://<frontend-loadbalancer-hostname>`. The LoadBalancer
forwards port 80 to `frontend:3000`; the frontend image proxies same-origin
`/api` requests to `http://backend:3001`. Backend and EVA remain internal
ClusterIP services. The backend sends EVA requests to `http://eva:8001`,
authenticated with the shared internal secret.

The frontend image **must include the `/api` proxy** and be built with
`NEXT_PUBLIC_HR_API_URL` set to the empty string; changing a runtime
environment variable cannot change the compiled browser URL. The backend
image **must include support for `ALLOW_INSECURE_COOKIES` before sync**;
the ConfigMap enables that opt-in for this HTTP demo only. Otherwise secure
cookies will not work over HTTP.

## Install Argo CD

These are lab setup steps for a running Kubernetes cluster. Run the
`kubectl` commands on the Ubuntu admin EC2 instance, or on another machine
whose kubeconfig has cluster-admin access.

```sh
kubectl get nodes
kubectl cluster-info
kubectl create namespace argocd
kubectl apply -n argocd \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl get pods -n argocd
kubectl wait --for=condition=Ready pods --all -n argocd --timeout=300s
```

The `stable` URL can change over time; pin an Argo CD release for a
reproducible installation.

For the Argo CD CLI on macOS:

```sh
brew install argocd
argocd version --client
```

For local access to the UI, run this on the machine with cluster access:

```sh
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Open `https://localhost:8080` on that machine. If port-forwarding runs on
the EC2 admin server, use an SSH tunnel from your Mac, then open the same
address on the Mac:

```sh
ssh -L 8080:127.0.0.1:8080 ubuntu@<ADMIN_EC2_HOST>
```

The initial certificate is self-signed. In another terminal with cluster
access, obtain the initial admin password using the CLI:

```sh
argocd admin initial-password -n argocd
```

If the CLI is not installed there, use:

```sh
kubectl get secret argocd-initial-admin-secret -n argocd \
  -o jsonpath='{.data.password}' | base64 -d
```

Do not share or commit the password. Rotate it after the first login.

Alternatively, the following changes the Argo CD service to a LoadBalancer:

```sh
kubectl patch svc argocd-server -n argocd \
  -p '{"spec":{"type":"LoadBalancer"}}'
```

This may expose the administration UI publicly and incur AWS charges.
Prefer port-forwarding; if using a LoadBalancer, restrict network access
and secure the UI before exposing it.

## Optional: previously installed NGINX controller

The following retained instructions are for an optional, separate controller
installation; the HTTP demo above does not use it. It installs the maintained
[NGINX Ingress Controller](https://github.com/nginx/kubernetes-ingress), not
the retired community ingress-nginx, using OCI Helm chart 2.9.1 and an Argo CD
version that supports OCI Helm sources.

After Argo CD is ready, run from the `HR-Gitops` directory:

```sh
kubectl apply -f argocd/nginx-ingress.yaml
kubectl -n argocd wait application/nginx-ingress \
  --for=jsonpath='{.status.sync.status}'=Synced --timeout=300s
kubectl -n nginx-ingress rollout status deployment/nginx-ingress-controller
kubectl -n nginx-ingress get pods,svc
kubectl get ingressclass nginx
```

This installs the controller and its own LoadBalancer only. The current
frontend Kustomization still includes `apps/frontend/ingress.yaml`; the direct
frontend LoadBalancer does not depend on it. Remove that resource from the
Kustomization in Git if you want Argo CD to prune the portal Ingress. Removing the
NGINX Application from the bootstrap Kustomization does not itself delete an
already installed Application, controller, or AWS LoadBalancer; decide
separately whether to remove them. They may continue to incur charges.

## Before bootstrap

1. Make EKS and Argo CD available. Your operator needs cluster access and
   permission to create namespaces, Secrets, ConfigMaps and Argo CD
   Applications. Configure repository access in Argo CD if the Git repository
   is private. EKS must be
   able to provision a reachable LoadBalancer, and worker nodes must pull
   the images. Configure image pull credentials separately if needed.
2. After the frontend LoadBalancer receives an external hostname, replace
   `WEB_ORIGIN` in `apps/backend/configmap.yaml` with the exact browser origin,
   for example `http://<frontend-loadbalancer-hostname>`, and sync the
   backend. If using a DNS name, use that same origin in the browser.
3. Replace each `docker.io/replace-me/...:latest` image in the three
   Kustomizations with an accessible image and immutable tag. CI can update
   each single `images` entry to the Docker Hub username and commit SHA.
   The frontend build must include the proxy and use the empty API URL
   described above; the backend image must include the cookie opt-in change.
4. Provision a PostgreSQL RDS database. Allow EKS workloads to reach its
   endpoint and port 5432 through VPC routing, security groups and network
   policies. Use the actual RDS DNS endpoint, not an IP or unrelated alias,
   for certificate hostname verification. The database user needs permissions
   to run migrations and seed roles.
5. Review the backend's authentication settings before exposure. Password
   registration and login are available; an unset `ALLOWED_EMAIL_DOMAINS`
   permits any email domain. Set this ConfigMap value to a comma-separated
   allowlist if needed. Google sign-in is disabled by default; to enable it,
   configure `GOOGLE_LOGIN_ENABLED: "true"` and `GOOGLE_CLIENT_ID` in the
   backend ConfigMap and authorize the HTTPS origin with Google; this HTTP
   demo is not suitable for that setup. Development login is disabled in
   production.

## Manually provision secrets and the RDS CA

Do not put real passwords, API keys, private keys, or Secret manifests in Git.
`examples/secret.example.yaml` is **only a dummy example**, excluded from
all Kustomizations; never apply it unchanged. Create the namespace before
creating these prerequisites:

```sh
kubectl create namespace itkhrportal
```

Identify the DB instance's CA certificate identifier, for example:

```sh
aws rds describe-db-instances --region <AWS_REGION> \
  --db-instance-identifier <DB_INSTANCE_ID> \
  --query 'DBInstances[0].CACertificateIdentifier' --output text
```

Obtain the corresponding region-specific CA certificate from the
[AWS RDS certificate documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.SSL.html)
and verify its source and identity. The installed Prisma 6 engine reads
`sslcert` as a **single PEM certificate**, not a CA bundle: select the one
matching the DB instance's CA, rather than using an arbitrary regional
bundle or its first certificate. Create the CA ConfigMap with that single
certificate. The existing key name is retained for compatibility; keep it
and the mount path consistent with the URL below:

```sh
kubectl -n itkhrportal create configmap rds-ca \
  --from-file=global-bundle.pem=/secure/path/matching-rds-ca.pem
```

If `rds-ca` already exists, update it separately with the matching single
certificate before restarting the backend.

Use your approved secret-management process to create the `Opaque` Secret
`itkhrportal-secrets` in namespace `itkhrportal` directly, outside Git.
The required keys are `DATABASE_URL` and a strong, nonempty
`INTERNAL_SERVICE_SECRET`. `GROQ_API_KEY` is optional: EVA uses Groq when
present and otherwise returns extractive lookup responses. There is no OpenAI
integration or OpenAI key in the current application.

Set `DATABASE_URL` to a Prisma PostgreSQL URL with the real RDS endpoint and
percent-encoded credentials, for example the structure shown in
`examples/secret.example.yaml`. Keep `sslmode=require`, `sslaccept=strict`
and `sslcert=/etc/itkhrportal/rds/global-bundle.pem`: the installed Prisma 6
engine reads `sslcert`, not `sslrootcert`, and Prisma's default certificate
acceptance is not strict. Update the existing Kubernetes Secret's
`DATABASE_URL` separately through your approved secret-management process and
restart the backend; changing the example does not update the Secret. Verify
the selected CA and RDS endpoint match and test the connection before relying
on it. See
[Prisma PostgreSQL TLS options](https://www.prisma.io/docs/orm/v6/overview/databases/postgresql#configuring-an-ssl-connection).
Protect Kubernetes Secrets with restrictive RBAC and encryption at rest.
Avoid putting secret values in shell history or command-line arguments.

The backend runs migrations and role seeding on every startup. For initial
administrator creation, also provide `INITIAL_ADMIN_EMAIL` and
`INITIAL_ADMIN_PASSWORD` in the same Secret; the password must be at least
12 characters outside development, and the account must change it at first
login. If the password is absent, only roles are seeded and no administrator
is created. Existing admin passwords are not overwritten. Provision these
values before starting the backend, then remove the password from the Secret
after successful initialization and restart the backend to remove it from the
pod environment. The backend uses one replica and `Recreate` to avoid
overlapping its own deployment's startup migrations; coordinate other
instances and migration jobs separately.

On Secret or ConfigMap rotation, restart affected deployments so environment
variables and database TLS settings are refreshed.

## CI image updates

Initialize this GitOps repository's `main` branch with these manifests before
running the service workflows. In each frontend, backend, and EVA repository,
configure these GitHub Actions repository secrets:

- `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` for publishing images.
- `GITOPS_TOKEN`: a fine-grained token with Contents read/write access to this
  GitOps repository. Its owner must be allowed to push to `main` by the branch
  protection rules.

The workflows update the matching Kustomization to an immutable commit-SHA
image tag and push the change to GitOps `main`; Argo CD auto-sync deploys the
resulting commit.

## Bootstrap

Publish these manifests to the repository's `main` branch after replacing
placeholders and reviewing the changes. With Argo CD already installed in
the `argocd` namespace, a cluster operator can create the three Applications:

```sh
kubectl apply -k argocd
```

They automatically sync and self-heal from `main`; deletion from Git prunes
managed resources. The current frontend Kustomization still includes the portal
Ingress; remove it from the resources list before expecting it to be pruned.
The manually created Secrets and `rds-ca` ConfigMap are not managed
or pruned by these Applications. Obtain the frontend Service's external
hostname with `kubectl -n itkhrportal get svc frontend`, update `WEB_ORIGIN`
as above, and verify demo login, API health, RDS connectivity and EVA
end-to-end. EVA may download its embedding model at runtime and needs
appropriate outbound access.

Local render checks do not contact a cluster:

```sh
kubectl kustomize apps/frontend
kubectl kustomize apps/backend
kubectl kustomize apps/eva
kubectl kustomize argocd
```
