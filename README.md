# Full CI/CD Example Repo (Jenkins Multibranch + Docker + Kubernetes + JUnit + Slack)

This repo contains a minimal Java (Maven) microservice, Jenkinsfile (Multibranch), Dockerfile,
Kubernetes manifests, and a sample JUnit test — ready to be used as a demo CI/CD pipeline.

## Contents
- `Jenkinsfile` - multibranch pipeline (checkout → test → build → push → deploy)
- `Dockerfile` - image definition
- `pom.xml` - maven project file
- `src/` - sample Java app and test
- `k8s/` - deployment and service manifests

## How to use (quick)
1. Git init & push this repo to GitHub.
2. Create Jenkins Multibranch Pipeline pointing to the repo; add credentials:
   - `github-token`, `dockerhub-creds`, `slack-webhook`, `kube-config` (if needed)
3. Configure GitHub webhook so Jenkins scans branches on push.
4. Ensure Jenkins agent has docker, kubectl, awscli installed (or use docker-in-docker agent).

## Notes
- This is a minimal example for interview/demo purpose. Adjust image names, cluster name, and credentials.
