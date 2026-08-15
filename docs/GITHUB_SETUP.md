# GitHub Repository Setup

## Recommended repository name

`observability-aws-fargate`

## Repository description

Deploy Prometheus and Grafana on Amazon EKS Fargate with Helm, Jenkins, EFS persistence, and reusable alerting configuration.

## Suggested topics

`aws, eks, fargate, kubernetes, prometheus, grafana, helm, jenkins, observability, devops, monitoring, efs`

## Create and push

```bash
cd observability-aws-fargate
git init
git branch -M main
git add .
git commit -m "Initial public release v1.0.0"
git remote add origin https://github.com/<YOUR_GITHUB_USERNAME>/observability-aws-fargate.git
git push -u origin main
```

## Create the v1.0.0 tag

```bash
git tag -a v1.0.0 -m "v1.0.0 - Initial public release"
git push origin v1.0.0
```

Then create a GitHub Release manually using the tag `v1.0.0` and copy the text from `RELEASE_v1.0.0.md`.
