## Introduction
This is a getting started guide to get your first CAF TLZ running in Azure.

### What is Cloud Adoption Framework?
To put it simply, it is a collection of concepts, tools, methods, and guides on designing an entire environment in Azure for an organization. [Read more](https://docs.microsoft.com/en-sg/azure/cloud-adoption-framework/overview).

### CAF Enterprise-Scale Landing Zone
For a small-scale setup, we can jump into Azure and start creating our VNETs, subnets for our multi-tier networks, add on a key vault, incorporate some policy and continue to refractor as we grow. However, it can be a mess over time. Enterprise Scale Landing Zone is part CAF, it let us design the enterprise environment structurally from the start. [Read more](https://docs.microsoft.com/en-sg/azure/cloud-adoption-framework/ready/landing-zone/).

### CAF for Azure Terraform landing zones
CAF TLZ essentially turns the landing zone design into Terraform IaC (infra-as-code). Go to [CAF Terraform Landingzones](https://github.com/Azure/caf-terraform-landingzones) readme for the overview. 

![](https://github.com/Azure/caf-terraform-landingzones/raw/main/_pictures/caf_elements.png)

There are 3 components that CAF TLZ implements for [terraform](https://learn.hashicorp.com/terraform?utm_source=terraform_io):
* CAF Terraform provider: the [provider](https://www.terraform.io/language/providers) need to run CAF terraform modules.
* [CAF Module](https://registry.terraform.io/modules/aztfmod/caf/azurerm/latest): for provisioning of Azure resources in CAF landing zone.
* [Enterprise-Scale Module](https://registry.terraform.io/modules/Azure/caf-enterprise-scale/azurerm/latest): for provisioning of enterprise-scale landing zone architecture.

> **Recap:** Terraform [Modules](https://learn.hashicorp.com/tutorials/terraform/module?in=terraform/modules) allow us to group resources together, define input variables that are used to change needed resource configuration parameters, define output variables that other resources or modules can use. Modules are basically like files with exposed input and output variables that facilitate reuse. 

## Deploying CAF TLZ

The deployment to Azure is handled by a CAF TLZ component called Rover. Essentially IaC code goes from Dev to Rover, then Rover deploy Azure.

### What is Rover?

[Rover](https://github.com/aztfmod/rover) is a container image that contains the Terraform binary and scripts for deploying CAF LTZ to azure. See it as a wrapper for provisioning terraform infrastructure and managing terraform state. In the CI/CD parlance, the Rover container is instantiated as runner for deployment job. 


### Developer Machine Pre-requsites

You need an Azure subscription and the following installed on your developer machine:

1. [Visual Studio Code](https://code.visualstudio.com/)
2. [Docker Desktop](https://www.docker.com/products/docker-desktop)
3. [Git](https://git-scm.com/downloads)


### Remote Development in Containers

Visual Studio Code has a neat extension call [Visual Studio Code Remote - Containers](https://code.visualstudio.com/docs/remote/containers) that let one run a Docker container as a development environment. We are going to use this extension to run the Rover container on your developer machine to push code to Azure.

Install this extension with the following steps:
1. Run the Docker Desktop application to start Docker. 
2. Confirm Docker is running with the following command:
```
$ docker --version
Docker version 20.10.5, build 55c4c88
```
3. Open Visual Studio Code
4. Install the *Remote - Containers* extension

![](https://code.visualstudio.com/assets/docs/remote/containers-tutorial/containers-extension.png)

5. Check installation - you will see a new green Status bar item at the far left.

![](https://code.visualstudio.com/assets/docs/remote/containers-tutorial/remote-status-bar.png)


The above steps are taken from [VS Code Remote Containers Tutorial](https://code.visualstudio.com/docs/remote/containers-tutorial).

## Deploying your first CAF TLZ
... *to be continued*

## Resources

**GitHub Repo**
- https://github.com/Azure/caf-terraform-landingzones
- https://github.com/Azure/caf-terraform-landingzones-starter
- https://github.com/aztfmod/terraform-azurerm-caf

**Terraform Registry**
- https://registry.terraform.io/modules/Azure/caf-enterprise-scale/azurerm/latest
- https://registry.terraform.io/modules/aztfmod/caf/azurerm/latest

**Others**
- [Terraform Tutorial](https://learn.hashicorp.com/terraform?utm_source=terraform_io)
- [How to Implement an Azure Landing Zone Using the Microsoft Cloud Adoption Framework](https://medium.com/the-factory-nl/how-to-implement-an-azure-landing-zone-using-the-microsoft-cloud-adoption-framework-caf-part-1-6ab66a305de6)

