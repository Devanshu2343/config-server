# SmartSure Config Repo

This folder is the exact content to place in your GitHub configuration repository.

## Suggested GitHub repository name

`smartsure-config-repo`

## Recommended files to push

- `application.yml`
- `application-dev.yml`
- `application-prod.yml`
- `eureka-server.yml`
- `auth-service.yml`
- `auth-service-dev.yml`
- `auth-service-prod.yml`
- `policy-service.yml`
- `policy-service-dev.yml`
- `policy-service-prod.yml`
- `claims-service.yml`
- `claims-service-dev.yml`
- `claims-service-prod.yml`
- `admin-report-service.yml`
- `admin-report-service-dev.yml`
- `admin-report-service-prod.yml`
- `api-gateway.yml`

## Config Server environment variables

For a public GitHub repository:

- `CONFIG_REPO_URI=https://github.com/<your-username>/smartsure-config-repo`
- `CONFIG_REPO_LABEL=main`

For a private GitHub repository:

- `CONFIG_REPO_URI=https://github.com/<your-username>/smartsure-config-repo`
- `CONFIG_REPO_LABEL=main`
- `CONFIG_REPO_USERNAME=<your-github-username>`
- `CONFIG_REPO_TOKEN=<your-github-personal-access-token>`

## Active profiles

- Local IDE runs use `dev` by default.
- Docker Compose uses `prod`.
# config-server
