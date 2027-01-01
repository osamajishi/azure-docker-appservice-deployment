# Deploying a Docker Container to Azure App Service

## Objective

Build a Docker image, push it to Azure Container Registry, and deploy it as a Linux web app on Azure App Service.

## Resources Created

- Container registry `demoregister`, Standard SKU, South Central US, login server `demoregister.azurecr.io`
- Container repository `dockerdemo` with tag `latest`, based on `mcr.microsoft.com/appsvc/dotnetcore:lts`
- App Service plan `lab-11193-2297488-4925a3052`, Basic B1, Linux, East US
- Web app `lab-11193-2297488-4925a305`, custom container, East US
- Log Analytics workspace `workspace-undefined`

## Implementation

### 1. Create the Dockerfile

Defined the container image in a Dockerfile using the ASP.NET Core base image, port 8080, the `ASPNETCORE_URLS` environment variable, and the hosting start entry point.

![Create Dockerfile](images/01-create-dockerfile.png)

### 2. Review the container registry

Opened `demoregister` in the Azure Portal and confirmed the Standard pricing plan, login server, and succeeded provisioning state.

![Container registry](images/02-container-registry.png)

### 3. Log in to the registry

Authenticated to `demoregister.azurecr.io` with `docker login` from Git Bash. The login succeeded.

![Docker login](images/03-docker-login.png)

### 4. Build the container image

Built the image from the Dockerfile in Visual Studio Code and tagged it for the registry repository.

![Build container image](images/04-build-container-image.png)

### 5. Verify the local image

Confirmed `demoregister.azurecr.io/dockerdemo:latest` was present in Docker Desktop, image ID `4d0671583aee`, size 1.08 GB.

![Verify local image](images/05-verify-local-image.png)

### 6. Push the image to the registry

Pushed the tagged image to Azure Container Registry from the Visual Studio Code terminal.

![Push container image](images/06-push-container-image.png)

### 7. Verify the registry repository

Confirmed the `dockerdemo` repository was present in the `demoregister` repositories view in the Azure Portal.

![Verify registry repository](images/07-verify-registry-repository.png)

### 8. Create the web app

Created the Linux App Service plan and the containerized web app from Visual Studio Code using the Azure App Service extension.

![Create web app](images/08-create-web-app.png)

### 9. Review the deployed resources

Reviewed the resource group to confirm the container registry, App Service plan, web app, and Log Analytics workspace were deployed.

![Resource group resources](images/09-resource-group-resources.png)

### 10. Review the web app

Opened the web app in the Azure Portal and confirmed it was Running on Linux with the Dotnetcore 8.0 runtime stack on the Basic B1 plan.

![Web app overview](images/10-web-app-overview.png)

## Validation

Opened the web app default domain in a browser. The Azure App Service landing page loaded, confirming the web app was running and reachable over HTTPS.

![Validate web app](images/11-validate-web-app.png)

## Key Learnings

- Writing a Dockerfile for an ASP.NET Core container
- Azure Container Registry login, push, and repository management
- Building and tagging Docker images in Visual Studio Code
- Deploying a custom container to a Linux App Service plan
- Validating a web app through its default domain
