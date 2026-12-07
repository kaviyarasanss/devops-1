# From a merged commit to a running app

CI answers "is this change safe to merge?". Deployment (CD) takes the merged code and makes it run for users. A typical container deployment adds these stages after CI passes on `main`:

```mermaid
flowchart LR
  A[Merge to main] --> B[CI: lint, tests, build]
  B --> C[Build Docker image<br/>tag = commit SHA]
  C --> D[Push image to a registry<br/>e.g. AWS ECR]
  D --> E[Tell the platform to run<br/>the new image<br/>e.g. AWS EKS / ECS]
  E --> F[Post-deployment<br/>health check]
  F -->|fails| G[Roll back to the<br/>previous image]
```

| Stage | What happens | In this repository |
|---|---|---|
| Build image | `docker build` packs `dist`, runtime packages and Node into one image | `Dockerfile`, built in CI by `kavi-docker-job-1` |
| Registry | The image is uploaded and stored, tagged with the commit SHA so every deploy can be traced to a commit | `Deploy-1` pushes `ghcr.io/kaviyarasanss/devops-1:<commit SHA>` to GitHub Container Registry |
| Run | A platform (Kubernetes, ECS, a VM with Docker) pulls the image and starts containers, usually several copies | `Deploy-1` pulls that image and rolls it out to 2 pods on a kind Kubernetes cluster with `k8s/`; `infra/main.tf` runs one container on the local Docker engine with Terraform |
| Health check | After the new version starts, the pipeline calls a health endpoint and only reports success if it answers | `GET /health`: Kubernetes probes call it on every pod, and `Deploy-1` calls it through the Service after the rollout |

## Who does what

- **CI** runs on every pull request and on `main`. It never needs the app to be deployed.
- **The registry** is storage only; nothing runs there.
- **The platform** decides where containers run, restarts crashed ones and replaces old versions with new ones.
- **The image's `CMD`** decides what starts inside each container (`node dist/main` here).
- **Shutdown hooks** (`app.enableShutdownHooks()`) let the platform stop old containers cleanly during a deploy.

## Credentials

`Deploy-1` logs in to GHCR with the run's own `GITHUB_TOKEN`, which GitHub creates for each run and expires when the run ends, and its kind cluster lives only inside the run. A deploy to a real cloud needs cloud credentials, so the workflow must log in to the cloud account. How a pipeline should get those credentials is covered in [aws-iam-oidc.md](aws-iam-oidc.md).
