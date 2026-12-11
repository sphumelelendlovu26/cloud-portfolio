# Azure Cloud Portfolio

A personal cloud portfolio built with React and deployed to Microsoft Azure App Service. This project demonstrates my practical learning in cloud computing, infrastructure as code, and CI/CD automation.

**Live Website:** https://sphumelele-cloud-portfolio.azurewebsites.net/

---

## Project Overview

I built this project to apply my knowledge of Microsoft Azure, Terraform, GitHub Actions, and React by creating and deploying a working portfolio website.

The project combines application development, infrastructure provisioning, and automated build workflows to demonstrate how different technologies can work together in a cloud environment.

## Technologies Used

| Technology | Purpose |
|---|---|
| React | Building the portfolio frontend |
| Vite | Development server and production build tooling |
| Tailwind CSS | Styling and responsive design |
| Microsoft Azure App Service | Hosting the web application |
| Terraform | Infrastructure as Code (IaC) |
| GitHub Actions | CI/CD workflow automation |

## Architecture

The project uses the following workflow:

1. Application code is maintained in GitHub.
2. GitHub Actions runs the CI workflow when code is pushed or a pull request is opened.
3. The workflow installs dependencies.
4. ESLint checks the application.
5. Vite builds the production application.
6. The build artifact is used in the deployment workflow.
7. The application is deployed to Azure App Service.

Terraform is used to provision and manage the Azure infrastructure.

## Features

- Responsive personal portfolio website.
- About section and technical skills.
- Projects showcase.
- Certifications section.
- Contact section.
- Automated application build.
- CI/CD workflow using GitHub Actions.
- Azure-hosted production website.
- Infrastructure provisioning using Terraform.

## CI/CD Pipeline

The GitHub Actions workflow includes:

- Push and pull request triggers.
- Manual workflow execution.
- Node.js setup.
- Dependency installation.
- Linting.
- Production build.
- Build artifact upload and download.
- Deployment to Azure App Service from the main branch.

## Infrastructure

Azure infrastructure is provisioned using Terraform, helping make resource configuration repeatable and version-controlled.

## Future Improvements

- Integrate Azure Application Insights for application monitoring.
- Explore performance metrics and availability monitoring.
- Improve application observability.
- Continue expanding Azure and DevOps capabilities.

## What I Learned

Through this project, I gained practical experience with:

- Hosting applications using Azure App Service.
- Understanding the relationship between web applications and cloud hosting.
- Provisioning Azure infrastructure with Terraform.
- Building CI/CD workflows using GitHub Actions.
- Managing production builds for React applications.
- Connecting application development with cloud infrastructure and automation.

## Live Demo

**Visit my portfolio:**  
https://sphumelele-cloud-portfolio.azurewebsites.net/

---

Built as part of my ongoing journey into Cloud Engineering and DevOps.
