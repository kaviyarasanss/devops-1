# devops-1

A small NestJS API used to practise a full CI pipeline: local checks before a commit, automated checks on every pull request, a Docker image that is built and started in CI, a Kubernetes deployment that is checked in CI, and a protected `main` branch.

The app has one endpoint that matters for the pipeline:

```
GET /health  →  {"status":"ok"}
```

## Pipeline

```mermaid
flowchart LR
  A[git commit] --> B[Pre-commit hook<br/>oxlint, Prettier, unit tests]
  B --> C[Push + pull request]
  C --> D[CI job kavi-job-1<br/>lint, format check, unit tests,<br/>e2e tests, build]
  D --> E[CI job kavi-docker-job-1<br/>build image, run container,<br/>call /health]
  E --> K[CI job kavi-k8s-job-1<br/>deploy to a Kubernetes cluster,<br/>call /health]
  K --> F{Required checks green?}
  F -->|yes| G[Squash merge to main]
  F -->|no| H[Merge blocked]
  G --> I[CI runs again on main]
```

| Stage | Where it runs | What it checks | Can it be skipped? |
|---|---|---|---|
| Pre-commit hook (`.husky/pre-commit`) | Developer laptop, on `git commit` | oxlint and Prettier on staged `.ts` files, unit tests | Yes, `git commit --no-verify` |
| `kavi-job-1` (`.github/workflows/ci.yml`) | GitHub Actions, Ubuntu | `npm ci`, lint, format check, unit tests, e2e tests, build | No, required check |
| `kavi-docker-job-1` | GitHub Actions, Ubuntu, after `kavi-job-1` | Docker image builds, container starts, `/health` answers | No, required check |
| `kavi-k8s-job-1` | GitHub Actions, Ubuntu, after `kavi-docker-job-1` | The `k8s/` files deploy to a throwaway Kubernetes cluster (kind), both pods become ready, `/health` answers through the Service | No, required check |

## Branch protection

`main` is protected by the `protect-main` ruleset:

- Changes reach `main` only through a pull request.
- `kavi-job-1`, `kavi-docker-job-1` and `kavi-k8s-job-1` must pass before merging.
- `main` cannot be deleted or force-pushed.
- Pull requests are merged with squash only, so each pull request becomes one commit on `main`.

## Deploy

`.github/workflows/deploy.yml` (`Deploy-1`) runs after `CI-1` passes on `main`, and can also be started by hand from the Actions tab:

1. Builds the image and pushes it to GitHub Container Registry as `ghcr.io/kaviyarasanss/devops-1:<commit SHA>`.
2. Starts a throwaway Kubernetes cluster (kind) that stands in for a real one such as AWS EKS.
3. Pulls that exact image from the registry, applies `k8s/` and rolls the image out to both pods.
4. Calls `/health` through the Service (the post-deployment health check).

Only one deployment runs at a time. See [docs/deployment-flow.md](docs/deployment-flow.md) for how this maps to a cloud deployment.

## Run locally

```bash
npm ci
npm run start:dev
curl http://localhost:3000/health
```

Checks (the same commands CI runs):

```bash
npm run lint
npm run format:check
npm test
npm run test:e2e
npm run build
```

`npm ci` also installs the pre-commit hook (the `prepare` script runs Husky).

## Run in Docker

```bash
docker build -t devops-1 .
docker run -d --name devops-1 -p 3000:3000 devops-1
curl http://localhost:3000/health
docker stop devops-1 && docker rm devops-1
```

The `Dockerfile` has two stages:

1. **build**: installs all packages and compiles TypeScript into `dist`.
2. **final image**: installs runtime dependencies only (`--omit=dev`), copies `dist` from the build stage, runs as the non-root `node` user and starts `node dist/main`.

The app listens on `PORT` (default `3000`), so another port can be set at start time:

```bash
docker run -d -e PORT=7777 -p 3000:7777 devops-1
```

The app enables NestJS shutdown hooks, so `docker stop` ends it cleanly (exit code 0) instead of force-killing it after 10 seconds.

## Run with Terraform

`infra/main.tf` runs the image built above as the container `devops-1-terraform` on port 8080. Terraform can run from its Docker image, so it does not need to be installed:

```bash
docker build -t devops-1 .
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -v "$PWD":/workspace -w /workspace/infra hashicorp/terraform:1.9.8 init
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -v "$PWD":/workspace -w /workspace/infra hashicorp/terraform:1.9.8 apply -auto-approve
for i in 1 2 3 4 5 6 7 8 9 10; do curl -fs http://localhost:8080/health && break; sleep 2; done
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -v "$PWD":/workspace -w /workspace/infra hashicorp/terraform:1.9.8 destroy -auto-approve
```

## Run on Kubernetes

`k8s/deployment.yaml` keeps 2 pods of the app running and restarts a pod whose `/health` stops answering. `k8s/service.yaml` puts one address in front of the pods. With Kubernetes turned on in Docker Desktop (Settings → Kubernetes), which uses images you built locally:

```bash
docker build -t devops-1:local .
kubectl apply -f k8s/
kubectl rollout status deployment/devops-1
kubectl get pods
kubectl port-forward service/devops-1 8080:80   # keep running; use a second terminal below
curl http://localhost:8080/health
kubectl delete pod <one-pod-name>   # Kubernetes starts a replacement by itself
kubectl get pods
kubectl delete -f k8s/
```

## Further reading

- [docs/code-review.md](docs/code-review.md): GitHub Actions checks vs GitHub features vs review apps such as CodeRabbit, and which ones block a merge.
- [docs/deployment-flow.md](docs/deployment-flow.md): build → registry → run → health check after CI.
- [docs/aws-iam-oidc.md](docs/aws-iam-oidc.md): IAM user access keys vs GitHub OIDC with an IAM role for a deploy workflow.
