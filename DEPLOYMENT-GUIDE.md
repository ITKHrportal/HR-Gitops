# ITKHRportal: AWS EKS deployment guide

This guide records the lab setup and explains how the repositories, CI,
Kubernetes, Argo CD and RDS fit together. Commands are examples for the Ubuntu
EC2 admin machine unless stated otherwise. Replace all angle-bracketed values.
Names and versions can differ in another environment.

> **Disposable HTTP demo only:** The frontend LoadBalancer serves HTTP, so
> passwords, cookies and application data are not encrypted in transit.
> Use fictional data and no real credentials. Production needs HTTPS, secure
> cookies, restricted access, a proper secrets manager and a security review.

The lab used `ap-northeast-1`, an Ubuntu admin EC2 instance, EKS, PostgreSQL
on RDS, GitHub Actions, Docker Hub and Argo CD. ECR is **not** used by the
current workflows; moving to ECR requires separate CI, image and permission
changes. AWS resources, especially EKS nodes, RDS and LoadBalancers, incur
charges.

## 1. Architecture and request flow

```text
Browser
  | HTTP :80
  v
AWS frontend LoadBalancer
  | Service frontend :80 -> targetPort http
  v
frontend Pod (Next.js :3000)
  | /api/* rewrite, server-to-server
  v
backend Service :3001 -> backend Pod (NestJS/Prisma :3001)
  |                                  |
  | TLS-verified PostgreSQL :5432    | HTTP + shared secret
  v                                  v
RDS PostgreSQL                  eva Service :8001 -> EVA Pod
                                                   |
                                                   +-> Groq, if configured
```

1. The browser requests the frontend's LoadBalancer hostname. Kubernetes
   forwards port 80 to the frontend Service's named `http` port, which maps
   to port 3000 on Pods labeled `app: frontend`.
2. The browser calls a relative path such as `/api/v1/health/ready` on the
   **same origin**. `HR-Frontend/next.config.ts` rewrites `/api/:path*` to
   `http://backend:3001/api/:path*` from the Next.js server. The browser does
   not need to resolve the Kubernetes-only `backend` hostname.
3. Kubernetes DNS resolves `backend` to the backend ClusterIP Service in the
   same namespace. The Service selects `app: backend` Pods and routes port
   3001 to their named `http` container port. The backend handles the request,
   uses PostgreSQL when needed, and returns the response through the proxy.
   The proxy also forwards login cookies.
4. For EVA chat, the backend calls `http://eva:8001/api/v1/chat` using
   `AI_API_BASE_URL`, with `INTERNAL_SERVICE_SECRET` in a request header.
   Both services read the same Secret key. The EVA Service selects
   `app: eva` Pods. Groq is optional; without its key EVA uses a fallback.
   `GROQ_MODEL` in the EVA Deployment selects `openai/gpt-oss-120b`, hosted
   by Groq; the model name does not mean requests go to the OpenAI API.

The frontend Dockerfile builds the proxy destination into the Next.js build
with `HR_API_PROXY_URL=http://backend:3001`, and sets
`NEXT_PUBLIC_HR_API_URL` to an empty string so browser requests are relative.
These are **build-time** settings; changing a runtime environment variable
does not rewrite an already-built browser bundle. The local development proxy
defaults to `http://localhost:3001`.

### Manifest connections

| File | Purpose |
| --- | --- |
| `apps/frontend/deployment.yaml` | Runs the frontend image, labels Pods and checks readiness/liveness. |
| `apps/frontend/service.yaml` | `LoadBalancer`, external port 80 to named `http` port 3000. |
| `apps/backend/deployment.yaml` | Runs the backend, loads configuration and Secret keys, mounts the RDS CA, and configures probes. |
| `apps/backend/service.yaml` | Internal ClusterIP Service at port 3001; selected by `app: backend`. |
| `apps/backend/configmap.yaml` | Non-secret environment settings including `WEB_ORIGIN` and `AI_API_BASE_URL`. |
| `apps/eva/deployment.yaml` and `service.yaml` | Run EVA and expose port 8001 internally. |
| `apps/*/kustomization.yaml` | Select resources and replace logical image names with registry names and tags. |
| `argocd/{frontend,backend,eva}.yaml` | Argo CD Applications pointing to each directory on GitOps `main`. |
| `examples/secret.example.yaml` | Placeholder Secret structure, not an actual credential or an automatically deployed resource. |

A Deployment creates and replaces Pods; a Service gives those changing Pods a
stable address using matching labels. A ConfigMap holds non-secret settings;
a Secret supplies sensitive values. Neither a Service nor a ConfigMap
contains the application code: the container image does.

**Current Ingress distinction:** `apps/frontend/kustomization.yaml` currently
also lists `ingress.yaml`; check your Git revision with
`kubectl kustomize apps/frontend`. The frontend LoadBalancer works independently
of that Ingress. To remove the portal Ingress dependency, remove the
`ingress.yaml` resource line in Git, review and push the change. With
automated pruning enabled, Argo CD should then remove that managed Ingress
on sync. This does **not** automatically uninstall the separately managed
NGINX Application, controller or its AWS LoadBalancer; those may continue to
incur charges. Do not delete them without reviewing their other uses.

## 2. Prepare AWS and the admin machine

1. Launch an Ubuntu EC2 admin instance and connect with SSH. Restrict its SSH
   access. Attach an EC2 IAM role using **EC2 > Instance > Actions > Security
   > Modify IAM role**. Give the role the permissions needed by the chosen
   `eksctl` operations; consult the current
   [eksctl IAM documentation](https://eksctl.io/usage/minimum-iam-policies/)
   rather than assuming broad administrator access. Outside AWS, use an
   appropriately scoped identity instead of an EC2 instance role.
2. Install tools on the admin instance:

   ```sh
   sudo snap install kubectl --classic
   sudo snap install aws-cli --classic
   curl --silent --location \
     "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" \
     | tar xz -C /tmp
   sudo mv /tmp/eksctl /usr/local/bin
   kubectl version --client
   aws --version
   eksctl version
   aws sts get-caller-identity
   ```

   The `amd64` archive is for x86-64 Ubuntu; use the matching release for
   other architectures. The `latest` URL changes; pin and verify releases
   for a reproducible installation. Use a `kubectl` version supported by
   your EKS Kubernetes version.
3. Create an EKS cluster if you do not already have one. Review AWS costs,
   available instance types, region, networking and the current `eksctl`
   documentation first:

   ```sh
   eksctl create cluster --name ITKcluster \
     --region ap-northeast-1 \
     --node-type t2.medium \
     --nodes-min 3 \
     --nodes-max 5
   kubectl get nodes
   kubectl cluster-info
   ```

   Creation takes time. Reuse an existing cluster instead of creating a
   second one. Size nodes for the actual workloads; example values are not a
   production sizing recommendation.

## 3. Create PostgreSQL on RDS

Create a PostgreSQL RDS instance and database through AWS, record its DB
instance identifier, endpoint and database name, and choose a database user
with the permissions needed for migrations and seeding. The lab used public
access; public access alone does not grant network access. Prefer private
subnets for production. Configure VPC routes and security groups so the EKS
workloads can reach the RDS endpoint on TCP 5432, restricting sources rather
than opening database access to the world.

Use the real RDS DNS endpoint in the database URL, not an IP address, so
certificate hostname verification can work. Encode special characters in
the username and password as URL components. Never put actual credentials in
this guide, Git, screenshots, or shell history.

## 4. Install Argo CD

Check cluster access, then install Argo CD. Skip namespace creation if it
already exists:

```sh
kubectl get nodes
kubectl cluster-info
kubectl create namespace argocd
kubectl apply -n argocd \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl get pods -n argocd
kubectl wait --for=condition=Ready pods --all -n argocd --timeout=300s
```

`stable` changes over time; pin an Argo CD release for reproducibility.
On a Mac, the optional CLI can be installed with `brew install argocd`.
For safer UI access, on the machine with cluster access run:

```sh
kubectl -n argocd port-forward svc/argocd-server 8080:443
```

Open `https://localhost:8080` on that machine. If forwarding on EC2, create
an SSH tunnel from the Mac:

```sh
ssh -L 8080:127.0.0.1:8080 ubuntu@<ADMIN_EC2_HOST>
```

In another cluster-connected terminal, retrieve the initial admin password
using `argocd admin initial-password -n argocd`, or:

```sh
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath='{.data.password}' | base64 -d
```

Do not share the output; change the password after login. A LoadBalancer for
the Argo CD UI is optional and can expose administration publicly and add
charges; port-forwarding is preferable.

### Optional: the previously installed NGINX controller

The lab also installed the maintained NGINX Ingress Controller using
`argocd/nginx-ingress.yaml` (OCI chart version 2.9.1). It is not required for
the direct frontend LoadBalancer. To reproduce that separate installation:

```sh
kubectl apply -f argocd/nginx-ingress.yaml
kubectl -n argocd wait application/nginx-ingress \
  --for=jsonpath='{.status.sync.status}'=Synced --timeout=300s
kubectl -n nginx-ingress rollout status deployment/nginx-ingress-controller
kubectl -n nginx-ingress get pods,svc
kubectl get ingressclass nginx
```

An Ingress with host `portal.example.com` routes only matching host requests;
opening its LoadBalancer hostname directly does not supply that host. The
direct frontend LoadBalancer avoids that DNS dependency. See the current
Ingress distinction in section 1 before changing any resources.

## 5. Create the namespace and RDS CA ConfigMap

Run from the GitOps directory. If `itkhrportal` already exists, skip creation:

```sh
kubectl create namespace itkhrportal
aws rds describe-db-instances --region ap-northeast-1 \
  --query 'DBInstances[].[DBInstanceIdentifier,CACertificateIdentifier]' \
  --output table
```

Match the CA identifier for **your** DB instance. In this lab the identifier
was `rds-ca-rsa2048-g1`; another instance or future rotation may use a
different CA.

Why a ConfigMap? RDS presents a server certificate when Prisma connects.
The backend needs the matching trusted CA to verify it. The CA certificate is
public, so a ConfigMap is appropriate; database credentials belong in a
Secret. The backend Deployment mounts ConfigMap `rds-ca` read-only under
`/etc/itkhrportal/rds`. The file key and URL path must match exactly.

Download the AWS regional bundle and split it into individual certificates:

```sh
RDS_CA_DIR=$(mktemp -d)
curl -fsSL \
  https://truststore.pki.rds.amazonaws.com/ap-northeast-1/ap-northeast-1-bundle.pem \
  -o "$RDS_CA_DIR/bundle.pem"
csplit -s -z -f "$RDS_CA_DIR/ca-" "$RDS_CA_DIR/bundle.pem" \
  '/-----BEGIN CERTIFICATE-----/' '{*}'
for cert in "$RDS_CA_DIR"/ca-*; do
  echo "$cert"
  openssl x509 -in "$cert" -noout -subject
done
```

`RDS_CA_DIR` is only a temporary working directory. Select the file whose
subject matches the instance CA identifier: `rds-ca-rsa2048-g1` matches
`RSA2048 G1`. **Do not assume the file number**; the bundle can change.
Replace the placeholder below with the selected path shown above:

```sh
kubectl -n itkhrportal create configmap rds-ca \
  --from-file=global-bundle.pem=<PATH_TO_MATCHING_SINGLE_CA_PEM> \
  --dry-run=client -o yaml | kubectl apply -f -
```

The key is named `global-bundle.pem` for compatibility, but for the Prisma
engine used by this project its contents must be the matching **single**
certificate, not the entire multi-certificate bundle. Consult
[AWS RDS certificate documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.SSL.html)
when the CA is rotated.

## 6. Create the Secret privately

Use your approved secret-management process to create `itkhrportal-secrets`
in the `itkhrportal` namespace. The example file describes the shape only;
never apply its placeholder values unchanged.

| Key | Purpose |
| --- | --- |
| `DATABASE_URL` | PostgreSQL endpoint and credentials, plus TLS options. |
| `INTERNAL_SERVICE_SECRET` | Shared random value used by backend and EVA. |
| `GROQ_API_KEY` | Optional Groq API key for EVA. |
| `INITIAL_ADMIN_EMAIL` | Optional initial administrator email. |
| `INITIAL_ADMIN_PASSWORD` | Optional initial administrator password; at least 12 characters outside development. |

Generate a new shared secret using `openssl rand -hex 32`, but keep its output
private. Use a strong, unique admin password. If using a local Secret manifest
for this disposable lab, store it **outside the Git checkout** with
restrictive permissions and apply it from there:

```sh
kubectl apply -f /secure/path/itkhrportal-secret.yaml
```

Never run `cat` on the real file in shared terminals or paste its contents into
chat. The GitOps ignore rules cover specific `secret.yaml`/`secret.yml` names
and patterns; they do not protect arbitrary filenames or files already tracked
by Git. If a real credential is exposed, revoke or rotate it, update the Secret
and restart affected workloads.

The `DATABASE_URL` structure is:

```text
postgresql://<USER>:<URL_ENCODED_PASSWORD>@<RDS_ENDPOINT>:5432/<DATABASE>?schema=public&sslmode=require&sslaccept=strict&sslcert=/etc/itkhrportal/rds/global-bundle.pem
```

For the installed Prisma 6 engine, use `sslcert`, **not** `sslrootcert`.
`sslmode=require` requests TLS; `sslaccept=strict` enables certificate
verification. Do not disable verification to work around a CA mismatch.
Changing the example file does not update a live Secret: apply your private
Secret, then restart the backend to reload its environment.

On startup the backend runs `prisma migrate deploy`, then `prisma db seed`,
then starts NestJS. If the optional initial admin password is absent, roles
are seeded without creating an administrator. A password shorter than 12
characters fails the seed outside development. Existing admin passwords are
not overwritten by the seed. After successful first-time initialization,
remove the initial password from the **live** Secret using your secret
management process and restart the backend; removing a key from a local
example alone does not remove it from an existing Secret.

## 7. Build images and configure GitHub Actions

Each service has its own `.github/workflows/docker-push.yml`. In each GitHub
repository configure Actions secrets:

* `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` for Docker Hub login.
* `GITOPS_TOKEN`, a fine-grained GitHub token with Contents read/write on
  `ITKHrportal/HR-Gitops`, allowed by the GitOps branch rules to push to
  `main`.

The GitOps repository must already have a `main` branch and its manifests.
The build runs on pushes to service `main` or manual dispatch. Successful
builds publish `latest` and a source-commit-SHA image tag. The GitOps job
updates the matching Kustomization to the SHA tag and pushes to GitOps
`main`. Argo CD observes Git and syncs the changed image to EKS.

Ensure the frontend image contains the `/api` proxy and the backend image
contains the demo cookie opt-in before using the HTTP setup. Confirm Actions
jobs complete and preserve their updated image names and tags when merging
other GitOps changes. An immutable SHA tag improves traceability; registry
policies are still needed to prevent overwriting tags.

### Frontend workflow explained line by line

The following is an annotated copy of
`HR-Frontend/.github/workflows/docker-push.yml`. The comments explain why each
setting or shell operation is present. If the workflow changes, the actual
workflow file is authoritative.

```yaml
name: Build and push Docker image # Human-readable Actions name.

on: # Events that start the workflow.
  push:
    branches: [main] # Build commits pushed to main.
  workflow_dispatch: # Allow a manual run.

permissions:
  contents: read # Minimum repository permission for checkout and reading main.

jobs:
  docker: # Build and publish the frontend image first.
    runs-on: ubuntu-latest # GitHub-hosted Linux runner.
    steps:
      - name: Check out repository # Make source files available.
        uses: actions/checkout@v4

      - name: Log in to Docker Hub # Authenticate before pushing.
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }} # Registry account.
          password: ${{ secrets.DOCKERHUB_TOKEN }} # Registry access token.

      - name: Build and push
        uses: docker/build-push-action@v6
        with:
          context: . # Build from this repository's Dockerfile and files.
          push: true # Publish rather than only building locally.
          build-args: |
            NEXT_PUBLIC_HR_API_URL=
          tags: | # Publish a convenience tag and a commit-specific tag.
            ${{ secrets.DOCKERHUB_USERNAME }}/itkhrportal-frontend:latest
            ${{ secrets.DOCKERHUB_USERNAME }}/itkhrportal-frontend:${{ github.sha }}

  update-gitops: # Change desired state only after the image build succeeds.
    needs: docker
    if: github.ref == 'refs/heads/main' # Do not deploy a non-main manual run.
    runs-on: ubuntu-latest
    concurrency:
      group: gitops-frontend # Serialize this workflow's GitOps updates.
      cancel-in-progress: false # Do not cancel an active update.
    steps:
      - name: Skip superseded main builds
        id: current-main # Later steps read this step's deploy output.
        env:
          GH_TOKEN: ${{ github.token }} # Authenticate GitHub CLI read.
          SOURCE_SHA: ${{ github.sha }} # Commit built by this run.
        shell: bash
        run: |
          set -euo pipefail # Fail on errors, unset variables, and failed pipes.
          current_sha=$(gh api "repos/${GITHUB_REPOSITORY}/git/ref/heads/main" --jq '.object.sha')
          if [ "$current_sha" = "$SOURCE_SHA" ]; then
            echo "deploy=true" >> "$GITHUB_OUTPUT" # Build is still main's tip.
          else
            echo "Skipping GitOps update: this build is no longer the current main commit."
            echo "deploy=false" >> "$GITHUB_OUTPUT"
          fi

      - name: Check out GitOps repository
        if: steps.current-main.outputs.deploy == 'true'
        uses: actions/checkout@v4
        with:
          repository: ITKHrportal/HR-Gitops # Separate desired-state repo.
          ref: main
          token: ${{ secrets.GITOPS_TOKEN }} # Must be able to push to main.
          path: gitops # Checkout into a separate directory.

      - name: Update frontend image in GitOps
        if: steps.current-main.outputs.deploy == 'true'
        working-directory: gitops
        env: # Pass the image identity and target file to the script.
          IMAGE_NAME: itkhrportal-frontend
          MANIFEST: apps/frontend/kustomization.yaml
          DOCKERHUB_USERNAME: ${{ secrets.DOCKERHUB_USERNAME }}
          IMAGE_TAG: ${{ github.sha }}
        shell: bash
        run: |
          set -euo pipefail
          git config user.name "github-actions[bot]" # Commit identity.
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          for attempt in {1..10}; do # Retry if another job updates GitOps.
            git fetch origin main # Read the latest remote desired state.
            git switch --detach origin/main # Start from that exact revision.
            base=$(git rev-parse HEAD) # Remember it to diagnose push failures.
            [[ "$DOCKERHUB_USERNAME" =~ ^[a-z0-9]+([._-][a-z0-9]+)*$ ]] || {
              echo "::error::DOCKERHUB_USERNAME must be a valid lowercase Docker Hub username."
              exit 1
            }
            [[ "$IMAGE_TAG" =~ ^[0-9a-f]{40}$ ]] || {
              echo "::error::IMAGE_TAG must be a 40-character commit SHA."
              exit 1
            }
            [[ $(grep -cE "^[[:space:]]*- name: ${IMAGE_NAME}$" "$MANIFEST") -eq 1 ]] || {
              echo "::error::Expected exactly one image named ${IMAGE_NAME} in ${MANIFEST}."
              exit 1
            }
            [[ $(grep -cE '^[[:space:]]*newName:' "$MANIFEST") -eq 1 ]] || {
              echo "::error::Expected exactly one newName field in ${MANIFEST}."
              exit 1
            }
            [[ $(grep -cE '^[[:space:]]*newTag:' "$MANIFEST") -eq 1 ]] || {
              echo "::error::Expected exactly one newTag field in ${MANIFEST}."
              exit 1
            }
            tmp_file=$(mktemp "${MANIFEST}.XXXXXX")
            sed -E \
              -e "s|^([[:space:]]*newName:).*|\\1 docker.io/${DOCKERHUB_USERNAME}/${IMAGE_NAME}|" \
              -e "s|^([[:space:]]*newTag:).*|\\1 ${IMAGE_TAG}|" \
              "$MANIFEST" > "$tmp_file"
            mv "$tmp_file" "$MANIFEST"
            grep -qE "^[[:space:]]*newName: docker.io/${DOCKERHUB_USERNAME}/${IMAGE_NAME}$" "$MANIFEST"
            grep -qE "^[[:space:]]*newTag: ${IMAGE_TAG}$" "$MANIFEST"
            if git diff --quiet -- "$MANIFEST"; then # Avoid an empty commit.
              echo "GitOps already references this image."
              exit 0
            fi
            git add -- "$MANIFEST" # Stage only the intended file.
            git commit -m "Deploy ${IMAGE_NAME}:${IMAGE_TAG}"
            if git push origin HEAD:main; then # Publish for Argo CD to observe.
              exit 0
            fi
            git fetch origin main # Determine whether another writer won.
            if [ "$(git rev-parse origin/main)" = "$base" ]; then
              echo "::error::GitOps push failed without a concurrent update; check token permissions and branch rules."
              exit 1
            fi
            echo "GitOps main changed concurrently; retrying against the latest revision."
            sleep "$((attempt * 2))" # Back off before retrying.
          done
          echo "::error::GitOps update failed after 10 concurrent-update retries."
          exit 1
```

The image update uses built-in Bash, `grep` and `sed`, so no Python
installation or YAML library is needed. It validates that the expected image,
`newName` and `newTag` fields each occur exactly once before editing the file.
That is intentionally a small text edit for this repository's stable
Kustomization layout; if the YAML structure changes, update the checks or use
a YAML-aware tool. The current frontend Dockerfile explicitly sets
`NEXT_PUBLIC_HR_API_URL=""` with `ENV`; it does not declare a matching Docker
`ARG`, so the workflow's `build-args` line is not what controls the value in
that Dockerfile. The Dockerfile's `HR_API_PROXY_URL` sets the internal proxy
target at build time. The stale-build check is a check before updating GitOps,
not a transaction that locks the service's main branch.

## 8. Deploy with Argo CD and access the app

Review the GitOps image names/tags, `WEB_ORIGIN`, and resources before
publishing `main`. Configure Argo CD repository access if the repo is private.
The frontend backend and EVA Applications use automatic sync, pruning and
self-healing; changes to Git can therefore affect the running cluster.

From `HR-Gitops` with cluster access:

```sh
kubectl apply -k argocd
kubectl -n argocd get applications
kubectl -n itkhrportal get deploy,pods,svc
kubectl -n itkhrportal get svc frontend
```

Wait for an external hostname. Set `WEB_ORIGIN` in
`apps/backend/configmap.yaml` to the exact browser origin, for example
`http://<FRONTEND_LB_HOSTNAME>` without a trailing slash. Commit and push that
GitOps change and allow Argo CD to sync; restart the backend if needed so
environment-variable changes are loaded. For this disposable demo only,
`ALLOW_INSECURE_COOKIES: "true"` allows session cookies over HTTP. Production
must use HTTPS and remove that opt-in.

Open `http://<FRONTEND_LB_HOSTNAME>/`. If a browser upgrades HTTP to HTTPS,
the HTTP-only demo may time out on port 443. Check from a terminal:

```sh
curl -I --max-time 10 http://<FRONTEND_LB_HOSTNAME>/
curl -i --max-time 10 http://<FRONTEND_LB_HOSTNAME>/api/v1/health/ready
kubectl -n itkhrportal rollout status deployment/frontend
kubectl -n itkhrportal rollout status deployment/backend
kubectl -n itkhrportal rollout status deployment/eva
```

A frontend HTTP response does not prove that login, EVA or RDS works. Verify
readiness and a demo login and chat separately, without exposing credentials.

## 9. Troubleshooting observed in the lab

* **`FailedMount: configmap "rds-ca" not found`:** create `rds-ca` in the
  same namespace with the key required by the Deployment. Check
  `kubectl -n itkhrportal describe pod <BACKEND_POD>`.
* **Prisma `P1011` / certificate verify failed:** confirm the instance CA
  identifier, the matching single PEM in `rds-ca`, and that the live Secret
  uses `sslcert` with the mount path and strict verification. Restart the
  backend after updating the Secret/CA. Also verify the actual RDS hostname;
  a successful certificate selection alone does not prove connectivity.
* **Seed error requiring 12 characters:** update the initial admin password
  privately and restart. Migrations may already have succeeded even though
  the later seed failed.
* **Chat returns 502 and EVA logs `groq_request_failed`:** check the configured
  Groq model, account access and key. The former default
  `llama-3.3-70b-versatile` was retired for free and developer accounts.
  Update `GROQ_MODEL` in GitOps to a model available to your account, sync
  and retry. A successful health probe does not test Groq.
* **`CrashLoopBackOff`:** get the application error, rather than assuming a
  probe or network failure:

  ```sh
  kubectl -n itkhrportal get pods
  kubectl -n itkhrportal logs <BACKEND_POD> -c backend --previous --tail=100
  kubectl -n itkhrportal logs <BACKEND_POD> -c backend --tail=100
  ```

  Remove passwords, URLs containing credentials, tokens and personal data
  before sharing logs.
* **Frontend timeout:** confirm port 80, browser HTTP/HTTPS behavior, the
  LoadBalancer's scheme, network access and security groups; inspect
  `kubectl -n itkhrportal describe svc frontend` and the selected endpoints.
* **Portal Ingress 404:** a host-specific rule such as `portal.example.com`
  does not match the LoadBalancer hostname. The direct frontend LoadBalancer
  is a different traffic path.

To rotate the shared internal secret, update the Secret and restart **both**
backend and EVA so they use the same new value. Rotate any exposed database,
admin or Groq credentials with their respective providers as well; do not
assume editing a Kubernetes Secret changes the password in RDS or the key at
the provider.
