# Getting Started

This guide is designed to help you get started with deploying AVD using the provided Bicep template(s) within this repository. Before you deploy, it is recommended to review the template(s) to understand the resources that will be deployed and the associated costs.

This accelerator is to be used as starter kit and you can expand its functionality by developing your own deployments. It is meant for creating a new AVD workload, so it cannot be used to maintain, modify or add resources to an existing or already deployed AVD workload from this accelerator. You can however, destroy the existing workload and use this accelerator to create a new AVD workloads.

## Prerequisites

Prior to deploying, you need to ensure you have met the following prerequisites:

- You have already deployed an ALZ architecture from a template reference implementation available. See [Deploying Enterprise-Scale Architecture in your own environment](https://github.com/Azure/Enterprise-Scale#deploying-enterprise-scale-architecture-in-your-own-environment).
- Access to the AVD Azure subscription(s) with owner permissions.
- Azure AD Connect is already configured and users are already synchronized from AD DS to Azure AD
- The account used for the deployment and the Active Directory Domain Join account cannot have multi-factor authentication (MFA) enabled.
- The Domain Controllers used for AD join purposes should be standard writable Domain Controllers, not Read Only Domain Controllers.
- You have the appropriate [licenses](https://docs.microsoft.com/azure/virtual-desktop/prerequisites#operating-systems-and-licenses) for proper AVD entitlement.
- If the new AVD workload will be connected (peered) with a Hub VNet, contributor permissions are required on the referenced Hub VNet.
- If using existing Virtual Networks, the deployment will fail if Private Endpoint policies are enabled. See the following article on disabling them: [Disable private endpoint network policy](https://docs.microsoft.com/azure/private-link/disable-private-endpoint-network-policy )

### Subscription requirements

- A set of new subscriptions has been created for Azure Virtual Desktop. We recommend two subscriptions, but a single subscription can be specified during deployment.
- The user or service principal must have rights at the tenant root as described here: [EnterpriseScale-Setup](https://github.com/Azure/Enterprise-Scale/blob/main/docs/EnterpriseScale-Setup-azure.md)
- The [Microsoft.DesktopVirtualization](https://docs.microsoft.com/azure/virtual-desktop/create-host-pools-azure-marketplace?tabs=azure-portal#final-requirements) resource provider must be registered in subscription(s) to be used for deployment.
- You will need the ObjectId of the **Windows Virtual Desktop** Enterprise Application (with Application Id **9cdead84-a844-4324-93f2-b2e6bb768d07**). This ObjectId is unique for each tenant and is used to give permissions for the [Start VM on Connect](https://docs.microsoft.com/azure/virtual-desktop/start-virtual-machine-connect) feature.


## What will be deployed

This reference implementation consists of 2 deployments:

1. **AVD shared resources (optional)**. Creates a new image from the Azure marketplace in an Azure compute gallery, optimized, patched and ready to be used. This deployment is optional and you can customize to extend functionality, like adding additional scripts to further customize your images.
2. **AVD baseline**. AVD workload and necessary resources to allow for feature add-ins, connectivity and monitoring as per operational best practices.

It is preferable to have a new subscriptions for each deployment respectively, adhering to the Azure Landing Zone guidance. However, they can also be deployed to existing subscriptions and single subscription if required, see [Resource Organization](https://docs.microsoft.com/azure/cloud-adoption-framework/scenarios/wvd/design-area-resource-organization) for further information.

Below is a representation of the Azure resources and organization that can be created with this reference implementation. The following input values were used as an example:

- **AVD baseline deployment**:
	- *avdWorkloadSubsId*: ID for Subscription name: Subscription AVD LZ
	- *deploymentPrefix*: app1
	- *avdManagementPlaneLocation*: East US 2
	- *avdSessionHostLocation*: East US 2
	- *avdUseCustomNaming*: false
	- *Unique string*: a1b2c3 (6 characters string calculated by the deployment)

- **Custom image deployment**:
	- *avdSharedServicesLocation*: East US 2
	- *avdSharedServicesSubId*:  ID for Subscription name: Subscription AVD Shared Services
	- *avdUseCustomNaming*: false
	- *Unique string*: a1b2c3 (6 characters string calculated by the deployment)

![AVD Shared Resources Subscription](./media/avd-accelerator-resource-organization-naming.png "AVD Shared resources deployment")

## Naming Standards

The accelerator has built-in resource naming automation based on [Microsoft Cloud Adoption Framework (CAF) best practices for naming convention](https://docs.microsoft.com/azure/cloud-adoption-framework/ready/azure-best-practices/resource-naming?WT.mc_id=Portal-Microsoft_Azure_CreateUIDef) and also uses the [recommended abbreviations for Azure resource types](https://docs.microsoft.com/azure/cloud-adoption-framework/ready/azure-best-practices/resource-abbreviations?WT.mc_id=Portal-Microsoft_Azure_CreateUIDef).

:page_with_curl: **Note:** The deployments will ask for a "Prefix" which will be included in all the deployed resources. The naming of resources is hard coded in the templates but can also be modified as required prior to deployment.

**Resource naming for the baseline deployment**

Resource Name | Resource Type | Optional | Notes
---------|----------|---------|----------|
 rg-avd-{Azure Region}-{Prefix}-service-objects | Resource Group | No
 vdws-{Azure Region}-{Prefix}-{nnn}| AVD Workspace | No
 vdpool-{Azure Region}-{Prefix} | AVD Host pool | No
 vdag-desktop-{Azure Region}-{Prefix}-{nnn} | AVD Application group (Desktop) | No
 vdag-rapp-{Azure Region}-{Prefix}-{nnn} | AVD Application group (RemoteApp) | No
 kv-avd-{Azure Region}-{Prefix}-{uniquestring} | Key vault | No
 id-avd-fslogix-{AzureRegion}-{Prefix} | Managed identity | No
 rg-avd-{AzureRegion}-{Prefix}-pool-compute | Resource Group | No
 avail-avd-{AzureRegion}-{Prefix}-{nnn} | Availability set | No
 osdisk-{AzureRegion}-avd-{Prefix}-{nnn} | Disk | No
 nic-{nn}-{VM name} | Network Interface | No
 vm-avd-{Prefix}-{nn} | Virtual Machine | No
 rg-avd-{AzureRegion}-{Prefix}-storage | Resource Group | No
 stavd-{unique string} | Storage account | No
 pe-{storage account name}-file | Private endpoint | No
 nic-{nn}-{private endpoint name} | Network Interface | No
 vm-fs-dj-{Prefix} | Virtual Machine | No |
 rg-avd-{Azure Region}-{Prefix}-network | Resource Group | Yes
 nsg-avd-{Azure Region}-{Prefix}-{nnn} | Network Security Group | Yes
 route-avd-{Azure Region}-{Prefix}-{nnn} | Route Table | Yes
 vnet-avd-{Azure Region}-{Prefix}-{nnn} | Virtual Network | Yes
 snet-avd-{Azure Region}-{Prefix}-{nnn} | Virtual Network | Yes

**Resource naming for the custom image deployment**

Resource Name | Resource Type | Optional | Notes
---------|----------|---------|----------|
 rg-{Azure Region}-avd-shared-resources | Resource Group | Yes |  
 gal-avd-{Azure Region}-{nnn} | Azure compute gallery | Yes
 avd_image_definition_{Image name}| Image Template | Yes
 kv-avd-{Azure Region}-{unique-string}| Key vault | Yes
 id-avd-deployscript-{Azure Region} | Managed Identity | Yes
 id-avd-imagebuilder-{Azure Region} | Managed Identity | Yes
 stavd{unique string} | Storage account | Yes
 avd_imagedefinition{image name} | VM image definition | Yes


**Resource tagging for the baseline deployment**
Resource Tag Name | Resource Tag Value | Optional | Notes
---------|----------|---------|----------|
Workload name |  |  |  
Workload type |  |  |  
Data classification |  |  |  
Department |  |  |  
Workload Criticality |  |  |  
Application name  |  |  |  
Workload SLA  |  |  |  
Operations team  |  |  |  
Owner  |  |  |  
Cost Center  |  |  |  
Environment type  |  |  |  
Creation date |  |  |  

**Resource tagging the custom image deployment**
Resource Tag Name | Resource Tag Value | Optional | Notes
---------|----------|---------|----------|
Image build name |  |  |  
Workload name |  |  |  
Data classification |  |  |  
Department |  |  |  
Workload Criticality |  |  |  
Application name  |  |  |  
Workload SLA  |  |  |  
Operations team  |  |  |  
Owner  |  |  |  
Cost Center  |  |  |  
Environment type  |  |  |  
Creation date |  |  |  
## Next Steps

Continue to [Deploy Azure Virtual Desktop Landing Zone Accelerator](https://github.com/Azure/avdaccelerator/wiki/Deploy-AVD-Landing-Zone-Accelerator)
