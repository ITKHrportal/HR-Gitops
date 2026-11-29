# ITKHRportal application and connectivity flow

This guide explains the application, its technologies, request paths, database
and EVA chatbot. It describes the repository configuration; the live cluster
may run different image tags or Git revisions until those changes are pushed
and synced. For installation and CI/CD, see
[DEPLOYMENT-GUIDE.md](DEPLOYMENT-GUIDE.md).

## 1. What is ITKHRportal?

ITKHRportal is a demo HR portal. An employee can sign in, see their profile,
payslips, attendance summary, holidays and leave balances, submit a leave
request, and ask EVA questions about available HR information. It also has
administrative authentication and role/permission data. Some records are
simulated, so describe it as a demo rather than a production HR system.

A short presentation explanation:

> The portal has a Next.js frontend, a NestJS backend and a Python EVA chatbot.
> Kubernetes Services connect the components on EKS. The backend uses Prisma
> to access PostgreSQL on RDS. For a chatbot question, the backend sends the
> employee's relevant context to EVA, which retrieves useful information and
> can use a Groq-hosted model to compose an answer.

## 2. Languages and tools

| Component | Language | Frameworks and responsibility |
| --- | --- | --- |
| Frontend | TypeScript | React and Next.js render the UI and proxy API requests. |
| Backend | TypeScript | NestJS handles APIs and business logic; Prisma accesses PostgreSQL. |
| EVA | Python | FastAPI provides the API; LangChain helps build the retrieval and model pipeline. |
| Database | SQL | PostgreSQL on Amazon RDS stores application data. |
| Infrastructure | YAML and shell | Kubernetes manifests, Argo CD and GitHub Actions describe deployment and delivery. |

TypeScript extends JavaScript with features including type checking. It is
compiled to JavaScript, which Node.js and browsers run. Prisma and Python's
Psycopg both help applications work with PostgreSQL, but they are different:
Psycopg is a Python PostgreSQL driver; Prisma is a TypeScript/JavaScript
database toolkit with a generated client, schema and migration tools. EVA does
not use Psycopg here; the backend supplies its HR context.

## 3. Complete connectivity map

```text
Browser
  | HTTP port 80
  v
AWS frontend LoadBalancer
  | Service "frontend": port 80 -> targetPort http
  | HR-Gitops/apps/frontend/service.yaml
  v
Frontend Pod: Next.js, named port http = 3000
  | HR-Gitops/apps/frontend/deployment.yaml
  | /api/* rewrite -> http://backend:3001/api/*
  | HR-Frontend/next.config.ts + HR-Frontend/Dockerfile
  v
Backend Service "backend": port 3001 -> targetPort http
  | HR-Gitops/apps/backend/service.yaml
  v
Backend Pod: NestJS, named port http = 3001
  | HR-Gitops/apps/backend/deployment.yaml
  |                                      |
  | PostgreSQL over verified TLS :5432   | POST /api/v1/chat, HTTP :8001
  | backend/deployment.yaml: Secret      | backend/configmap.yaml:
  | DATABASE_URL + rds-ca mount          | AI_API_BASE_URL=http://eva:8001
  |                                      | HR-Backend/src/employee-portal/
  |                                      | eva.service.ts: sends request
  v                                      v
RDS PostgreSQL                      Service "eva": port 8001
  HR-Backend/prisma/schema.prisma        | HR-Gitops/apps/eva/service.yaml
                                         v
                                    EVA Pod: FastAPI :8001
                                         | HR-Gitops/apps/eva/deployment.yaml
                                         | HR-AVAbot/src/itkhrportal_ai/chat.py
                                         |
                                         | HTTPS, if Groq is configured
                                         v
                                    Groq-hosted model
                                    HR-AVAbot/src/itkhrportal_ai/rag.py
```

Paths are relative to the parent directory containing the four checkouts
`HR-Gitops`, `HR-Frontend`, `HR-Backend` and `HR-AVAbot`. In the two shortened
diagram labels, `backend/` means `HR-Gitops/apps/backend/`. On your admin
server, locate each checkout first; only the repositories you cloned are
available there. For example, from the parent directory:

```sh
grep -nE 'HR_API_PROXY_URL|NEXT_PUBLIC_HR_API_URL' HR-Frontend/Dockerfile
grep -nE 'source:|destination:' HR-Frontend/next.config.ts
grep -nE 'AI_API_BASE_URL|WEB_ORIGIN' HR-Gitops/apps/backend/configmap.yaml
grep -nE 'baseUrl|fetch\(' HR-Backend/src/employee-portal/eva.service.ts
```

`HR-Frontend/lib/api.ts` builds the browser's relative `/api/v1` request;
`HR-AVAbot/src/itkhrportal_ai/chat.py` chooses the Groq model and invokes the
chain, while `rag.py` implements retrieval and the prompt. The RDS URL is
stored in a Kubernetes Secret, not in the Deployment file. Do not print or
share the Secret.

Services and Pods in this setup are in the `itkhrportal` namespace. Kubernetes
DNS lets one Pod resolve a same-namespace Service by its name, such as
`backend` or `eva`. The browser does **not** resolve those internal names:
the Next.js server makes the backend request. Backend and EVA Services are
ClusterIP Services, meaning they are internal rather than publicly exposed by
their own LoadBalancers.

A **Deployment** defines and manages Pods. A **Service** finds Pods using a
label selector and provides a stable network address as Pods change. `port`
is the Service port; `targetPort` is the port on a selected Pod. Here,
`targetPort: http` refers to the container port named `http`.

The frontend is directly exposed through a LoadBalancer. The current frontend
Kustomization also lists the older host-based Ingress; that separate path is
not needed for the direct LoadBalancer. The previously installed NGINX
controller and its LoadBalancer are separate resources and may still exist.

## 4. Browser to frontend

In `HR-Gitops/apps/frontend/service.yaml`:

```yaml
metadata:
  name: frontend
spec:
  type: LoadBalancer
  selector:
    app: frontend
  ports:
    - name: http
      port: 80
      targetPort: http
```

The Service selects Pods labeled `app: frontend`.
`HR-Gitops/apps/frontend/deployment.yaml` gives those Pods a named `http`
container port of `3000`. Consequently, the browser connects to the AWS
LoadBalancer on port 80, and the Service routes traffic to the frontend
container on port 3000.

## 5. Frontend to backend: exact configuration

### Browser API request

`HR-Frontend/lib/api.ts` uses an empty API base by default:

```ts
export const apiBase = process.env.NEXT_PUBLIC_HR_API_URL ?? '';
// ...
fetch(`${apiBase}/api/v1${path}`, {
  method,
  credentials: 'include',
  headers,
});
```

With an empty base, a request to `/me/dashboard` becomes
`/api/v1/me/dashboard` on the **same origin** as the frontend. The browser
doesn't call `backend:3001` directly. `credentials: 'include'` permits cookies
to accompany the request; non-GET requests also carry the CSRF token.

### Next.js proxy

`HR-Frontend/next.config.ts` is the Next.js configuration file:

```ts
const nextConfig: NextConfig = {
  output: 'standalone',
  async rewrites() {
    return {
      beforeFiles: [{
        source: '/api/:path*',
        destination: `${process.env.HR_API_PROXY_URL ?? 'http://localhost:3001'}/api/:path*`,
      }],
    };
  },
};
```

`output: 'standalone'` produces output suitable for the frontend container.
The rewrite forwards `/api/*` to the backend without changing the browser's
visible origin. `beforeFiles` makes this rewrite run before filesystem routes.
If `HR_API_PROXY_URL` is unset, local development defaults to
`http://localhost:3001`.

`HR-Frontend/Dockerfile` supplies the Kubernetes address **during the build**:

```dockerfile
ENV NEXT_PUBLIC_HR_API_URL="" HR_API_PROXY_URL=http://backend:3001
RUN npm run build
```

The API base and rewrite destination are built into the frontend output.
Changing runtime environment variables alone does not change this already-built
configuration; rebuild the image if the build-time values change.

For example:

```text
Browser:  GET http://<frontend-host>/api/v1/me/dashboard
Next.js:  GET http://backend:3001/api/v1/me/dashboard
```

### Backend Service and Pod

`HR-Gitops/apps/backend/service.yaml`:

```yaml
metadata:
  name: backend
spec:
  selector:
    app: backend
  ports:
    - name: http
      port: 3001
      targetPort: http
```

The type defaults to `ClusterIP`. The Service selects `app: backend`;
`HR-Gitops/apps/backend/deployment.yaml` supplies that label and defines
container port `http: 3001`. Kubernetes DNS resolves `backend` to the Service,
and the Service routes traffic to a ready backend Pod.

## 6. Backend APIs, login and `WEB_ORIGIN`

The backend sets the API prefix `api/v1` in `HR-Backend/src/main.ts`.
`HR-Backend/src/employee-portal/employee-portal.controller.ts` declares
the routes and delegates business logic to services. Examples:

| Method and path | Purpose |
| --- | --- |
| `POST /api/v1/auth/login` | Sign in with email and password. |
| `GET /api/v1/me/dashboard` | Read the signed-in employee's dashboard. |
| `GET /api/v1/me/payslips` | Read their payslips. |
| `GET /api/v1/me/leave` | Read leave information. |
| `POST /api/v1/me/leave/requests` | Submit a leave request. |
| `POST /api/v1/me/eva/chat` | Ask EVA a question. |

`GET` normally retrieves information; `POST` submits data or requests an
operation. The `EmployeeSessionGuard` checks the session cookie against the
stored session and active user, then checks the CSRF token for non-GET,
non-HEAD and non-OPTIONS requests. It supplies the employee identity to the
controller. A cookie is not the employee's database password.

`HR-Gitops/apps/backend/configmap.yaml` supplies non-secret backend settings:

```yaml
NODE_ENV: production
PORT: "3001"
WEB_ORIGIN: http://replace-with-frontend-loadbalancer-hostname
ALLOW_INSECURE_COOKIES: "true"
AI_API_BASE_URL: http://eva:8001
```

The backend Deployment imports this ConfigMap using `envFrom`.
`WEB_ORIGIN` is used in `HR-Backend/src/main.ts` for CORS:

```ts
app.enableCors({
  origin: process.env.WEB_ORIGIN ?? 'http://localhost:3000',
  credentials: true,
});
```

CORS controls whether a browser can read a response for a **cross-origin**
request; it is not service discovery or authentication. The normal
browser-to-Next.js proxy path is same-origin, so it generally does not require
CORS. Replace the placeholder with the exact frontend origin when direct
cross-origin browser access is needed. It does not configure backend-to-EVA
traffic.

`ALLOW_INSECURE_COOKIES: "true"` is an explicit opt-in for this HTTP demo.
Without HTTPS, browser traffic, credentials, cookies and HR data are
unencrypted. Use only disposable data; production requires HTTPS and secure
cookies. Backend-to-EVA traffic is also HTTP in these manifests, so the shared
secret and context are not encrypted on that hop.

## 7. Backend to PostgreSQL on RDS

The backend gets `DATABASE_URL` from the Kubernetes Secret
`itkhrportal-secrets`, configured in
`HR-Gitops/apps/backend/deployment.yaml`. The URL contains the RDS hostname,
port 5432, database name, credentials and TLS options. Do not print or commit
the real URL. Network routing and RDS security groups must permit the
connection from the EKS workloads.

`HR-Backend/prisma/schema.prisma` declares the PostgreSQL data models,
relationships, constraints and the generated Prisma client. The backend uses
Prisma to query RDS. The versioned SQL migrations in
`HR-Backend/prisma/migrations/` define database changes; the backend image
runs `prisma migrate deploy` and `prisma db seed` before starting the API.
The seed creates roles and permissions and can create the initial admin.
See the deployment guide for the initial-password requirements.

Prisma's `schema.prisma` is a **configuration/model file**; it is not the same
thing as PostgreSQL's `public` schema, which is a database namespace.

### Why the RDS CA ConfigMap?

RDS presents a certificate during TLS connection setup. The backend needs a
trusted matching CA certificate to verify the server rather than merely
encrypting traffic without verifying identity.

* The public CA certificate is stored in ConfigMap `rds-ca`.
* The Deployment mounts it read-only at `/etc/itkhrportal/rds`.
* The current Prisma engine reads a matching **single** CA certificate from
  the file named `global-bundle.pem` using the `sslcert` URL parameter.
* `sslmode=require` and `sslaccept=strict` require TLS and certificate
  verification. Credentials remain in the Secret, not the ConfigMap.

See the [RDS CA setup](DEPLOYMENT-GUIDE.md#5-create-the-namespace-and-rds-ca-configmap)
for selecting the certificate matching the RDS instance. The ConfigMap name
does not itself establish database connectivity; DNS, networking, credentials
and the matching CA must all be correct.

### Application tables

The two repository migrations define **27 application tables**:

| Area | Tables |
| --- | --- |
| Accounts and access | `users`, `auth_sessions`, `roles`, `permissions`, `user_roles`, `role_permissions` |
| Organization | `employees`, `departments`, `designations` |
| Payroll and attendance | `compensation_history`, `payroll_runs`, `payroll_records`, `attendance` |
| Leave and holidays | `leave_policies`, `leave_balances`, `leave_requests`, `holidays` |
| Documents | `employee_documents`, `document_versions`, `document_processing_jobs` |
| EVA | `chat_sessions`, `chat_messages`, `eva_knowledge_chunks` |
| Operations and demo data | `audit_logs`, `simulation_configurations`, `simulation_jobs`, `system_settings` |

Prisma maintains `_prisma_migrations` separately to record applied migrations.
Document version records include storage keys and metadata; this does not by
itself prove that an S3 upload pipeline is deployed. The actual live database
should be checked separately if its migration state is uncertain.

## 8. Backend to EVA: exact configuration

1. `HR-Gitops/apps/backend/configmap.yaml` sets:

   ```yaml
   AI_API_BASE_URL: http://eva:8001
   ```

2. `HR-Gitops/apps/backend/deployment.yaml` loads `backend-config` with
   `envFrom`. The backend code in
   `HR-Backend/src/employee-portal/eva.service.ts` reads the variable and
   sends a `POST` to `${baseUrl}/api/v1/chat`. It sends the question, recent
   history and selected candidate context as JSON and supplies the
   `x-internal-secret` header.
3. `HR-Gitops/apps/eva/service.yaml` defines Service `eva`, port `8001`, and
   selector `app: eva`. The EVA Deployment sets that label and the named
   `http` container port to `8001`.
4. Both Deployments read `INTERNAL_SERVICE_SECRET` from the same
   `itkhrportal-secrets` Secret. EVA checks the header against its configured
   secret before processing a chat request.

```text
Backend Pod → http://eva:8001/api/v1/chat → EVA Service → EVA Pod
```

The secret authenticates this internal request; it does not encrypt the HTTP
connection. Changing the Secret requires restarting both workloads to reload
their environment values.

## 9. How EVA uses RAG

RAG means **retrieval-augmented generation**: retrieve useful information,
then provide it to a language model alongside the question.

For “What is my leave balance?”:

1. The frontend calls `POST /api/v1/me/eva/chat` through the Next.js proxy.
   The backend checks the employee session and CSRF token.
2. `HR-Backend/src/employee-portal/eva.service.ts` loads or creates the
   employee's chat session and reads recent messages.
3. `HR-Backend/src/employee-portal/knowledge.service.ts` reads candidates
   from `eva_knowledge_chunks`: that employee's chunks and company-wide
   chunks. Those chunks are prepared from HR data and company policies by
   the backend; EVA does not query RDS directly.
4. The backend sends these candidates, recent history and the question to
   EVA. `HR-AVAbot/src/itkhrportal_ai/chat.py` validates the shared secret.
5. `HR-AVAbot/src/itkhrportal_ai/rag.py` retrieves relevant chunks using
   BM25 keyword search and, when available, FastEmbed embeddings with FAISS
   semantic search. If embeddings are not ready, it uses keyword search.
   The employee profile is included separately when present.
6. With a Groq API key, LangChain combines the retrieved context, recent
   history, question and prompt, then calls the configured model through
   Groq. The prompt instructs it to answer from the supplied context and
   avoid inventing information. These instructions are not a guarantee of
   accuracy or a replacement for authorization and security controls.
7. EVA returns an answer and source IDs. The backend records the chat
   messages and citations in PostgreSQL and sends the response back through
   Next.js to the browser.

If `GROQ_API_KEY` is absent, EVA returns an extractive lookup instead of a
generated answer. If a configured Groq request fails, EVA returns an error;
it does not automatically fall back. The current GitOps manifest selects
`openai/gpt-oss-120b` **on Groq**. The name identifies the model; the
configured provider remains Groq.

Selected HR context and conversation history can be sent to that external
provider. Use only permitted demo data, review provider handling and costs,
and do not treat prompt instructions as a privacy guarantee.

## 10. CI/CD and operations

Each service repository's GitHub Actions workflow builds and publishes a
Docker Hub image. After a successful build, the workflow updates that
service's image name and commit-SHA tag in the GitOps repository. Argo CD
monitors GitOps `main`, renders each Kustomization and syncs the desired
resources to EKS. A local file change is not deployed until it is pushed and
the relevant Argo CD Application syncs.

Useful read-only checks from a machine with cluster access:

```sh
kubectl -n itkhrportal get deploy,pods,svc
kubectl -n itkhrportal describe svc frontend
kubectl -n itkhrportal describe svc backend
kubectl -n itkhrportal describe svc eva
kubectl -n argocd get applications
```

Health probes show whether a Pod's health endpoints respond; they do not
prove that a full login, RDS query or Groq chat succeeds. See
[deployment troubleshooting](DEPLOYMENT-GUIDE.md#9-troubleshooting-observed-in-the-lab)
for sanitized log checks.
