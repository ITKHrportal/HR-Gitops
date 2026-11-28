# ITKHRportal GitOps

These manifests are a starting template, not a deployed environment. Argo CD
manages separate frontend, backend, and EVA applications and the maintained
[NGINX Ingress Controller](https://github.com/nginx/kubernetes-ingress) (not
the retired community ingress-nginx). Its OCI Helm chart is pinned to 2.9.1;
use an Argo CD version that supports OCI Helm sources. The controller's
default `nginx` IngressClass and LoadBalancer Service are used.

## Traffic

The browser uses `https://portal.example.com`: `/api` goes to
`backend:3001` without rewriting and `/` goes to `frontend:3000`. The
backend sends EVA requests to `http://eva:8001`, authenticated with the
shared internal secret. EVA is a ClusterIP service and has no Ingress.
TLS terminates at the controller, which redirects HTTP to HTTPS. Production
backend cookies are secure and require HTTPS. The frontend image **must be
built** with `NEXT_PUBLIC_HR_API_URL` set to the empty string; changing a
runtime environment variable cannot change the compiled browser URL.

## Before bootstrap

1. Make EKS and Argo CD available. Your operator needs cluster access and
   permission to create namespaces, Secrets, ConfigMaps and Argo CD
   Applications. Configure repository access in Argo CD if the Git repository
   is private and ensure Argo CD can pull the public OCI chart. EKS must be
   able to provision a reachable LoadBalancer, and worker nodes must pull
   the images. Configure image pull credentials separately if needed.
2. Replace `portal.example.com` in `apps/frontend/ingress.yaml` (both host
   fields) and `apps/backend/configmap.yaml` with the same real hostname.
   The backend `WEB_ORIGIN` must include `https://`. Use a valid certificate
   for that hostname and point DNS to the controller LoadBalancer. Until
   DNS and TLS are configured, this template is not ready for browser use.
3. Replace each `docker.io/replace-me/...:latest` image in the three
   Kustomizations with an accessible image and immutable tag. CI can update
   each single `images` entry to the Docker Hub username and commit SHA.
   The frontend build must use the empty API URL described above.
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
   backend ConfigMap and authorize the HTTPS origin with Google. Development
   login is disabled in production.

## Manually provision secrets and the RDS CA

Do not put real passwords, API keys, private keys, or Secret manifests in Git.
`examples/secret.example.yaml` is **only a dummy example**, excluded from
all Kustomizations; never apply it unchanged. Create the namespace before
creating these prerequisites:

```sh
kubectl create namespace itkhrportal
```

Obtain the current AWS RDS CA bundle for the database region from the
[AWS RDS certificate documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.SSL.html),
verify its source and create the CA ConfigMap. Keep the key name and mount
path consistent with the URL below:

```sh
kubectl -n itkhrportal create configmap rds-ca \
  --from-file=global-bundle.pem=/secure/path/global-bundle.pem
```

Use your approved secret-management process to create the `Opaque` Secret
`itkhrportal-secrets` in namespace `itkhrportal` directly, outside Git.
The required keys are `DATABASE_URL` and a strong, nonempty
`INTERNAL_SERVICE_SECRET`. `GROQ_API_KEY` is optional: EVA uses Groq when
present and otherwise returns extractive lookup responses. There is no OpenAI
integration or OpenAI key in the current application.

Set `DATABASE_URL` to a Prisma PostgreSQL URL with the real RDS endpoint and
percent-encoded credentials, for example the structure shown in
`examples/secret.example.yaml`. Keep `sslmode=require`, `sslaccept=strict`
and `sslrootcert=/etc/itkhrportal/rds/global-bundle.pem`: Prisma's default
certificate acceptance is not strict. Verify the CA bundle and RDS endpoint
match and test the connection before relying on it. See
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

Create a TLS Secret named `itkhrportal-tls` in the same namespace from the
valid certificate chain and private key, using your approved process; for
example, with files stored outside this repository:

```sh
kubectl -n itkhrportal create secret tls itkhrportal-tls \
  --cert=/secure/path/fullchain.pem --key=/secure/path/private-key.pem
```

On Secret or ConfigMap rotation, restart affected deployments so environment
variables and database TLS settings are refreshed. Keep the TLS Secret current.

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
the `argocd` namespace, a cluster operator can create the four Applications:

```sh
kubectl apply -k argocd
```

They automatically sync and self-heal from `main`; deletion from Git prunes
managed resources. The manually created Secrets and `rds-ca` ConfigMap are
not managed or pruned by these Applications. Obtain the controller Service's
external address, configure DNS, and verify HTTPS, login, API health, RDS
connectivity and EVA end-to-end before treating the system as ready. EVA may
download its embedding model at runtime and needs appropriate outbound access.

Local render checks do not contact a cluster:

```sh
kubectl kustomize apps/frontend
kubectl kustomize apps/backend
kubectl kustomize apps/eva
kubectl kustomize argocd
```
