# Getting Started

This guide is designed to help you get started with deploying AVD using the provided Bicep template(s) within this repository. Before you deploy, it is recommended to review the template(s) to understand the resources that will be deployed and the associated costs.

This accelerator is to be used as starter kit and you can expand its functionality by developing your own deployments. It is meant for creating a new AVD workload, so it cannot be used to maintain, modify or add resources to an existing or already deployed AVD workload from this accelerator. You can however, destroy the existing workload and use this accelerator to create a new AVD workloads.

## Prerequisites

Prior to deploying, you need to ensure you have met the following prerequisites:

- Recommended: you have already deployed an ALZ architecture from a template reference implementation available. See [Deploying Enterprise-Scale Architecture in your own environment](https://github.com/Azure/Enterprise-Scale#deploying-enterprise-scale-architecture-in-your-own-environment).
- Access to the AVD Azure Subscription(s) with owner permissions.
- Azure AD Connect is already configured and users are already synchronized from AD DS to Azure AD
- The account used for the deployment and the Domain Join account cannot have multi-factor authentication (MFA) enabled.
- The Domain Controllers used for AD join purposes should be standard writable Domain Controllers, not Read Only Domain Controllers.
- You have the appropriate [licenses](https://docs.microsoft.com/azure/virtual-desktop/prerequisites#operating-systems-and-licenses) for proper AVD entitlement.
- If the new AVD workload will be connected (peered) with a Hub VNet, contributor permissions are required on the referenced Hub VNet.
- If using existing Virtual Networks, the deployment will fail if Private Endpoint policies are enabled. See the following article on disabling them: [Disable private endpoint network policy](https://docs.microsoft.com/azure/private-link/disable-private-endpoint-network-policy )

### Subscription requirements

- A set of new subscriptions has been created for Azure Virtual Desktop. We recommend two subscriptions, but a single subscription can be specified during deployment.
- The user or service principal must have rights at the tenant root as described here: [EnterpriseScale-Setup](https://github.com/Azure/Enterprise-Scale/blob/main/docs/EnterpriseScale-Setup-azure.md)
- The [Microsoft.DesktopVirtualization](https://docs.microsoft.com/azure/virtual-desktop/create-host-pools-azure-marketplace?tabs=azure-portal#final-requirements) resource provider must be registered in subscription(s) to be used for deployment.
- You will need the ObjectId of the **Azure Virtual Desktop** (may also be found as Windows Virtual Desktop) Enterprise Application (with Application Id **9cdead84-a844-4324-93f2-b2e6bb768d07**). This ObjectId is unique for each tenant and is used to give permissions for the [Start VM on Connect](https://docs.microsoft.com/azure/virtual-desktop/start-virtual-machine-connect) feature.

## What will be deployed

This reference implementation consists of 2 deployments:

1. **AVD shared resources**. Creates a new image from the Azure marketplace in an Azure compute gallery, optimized, patched and ready to be used. This deployment is optional and you can customize to extend functionality, like adding additional scripts to further customize your images.
2. **AVD baseline**. AVD workload and necessary resources to allow for feature add-ins, connectivity and monitoring as per operational best practices.

It is preferable to have a new subscriptions for each deployment respectively, adhering to the Azure Landing Zone guidance. However, they can also be deployed to existing subscriptions and single subscription if required, see [Resource Organization](https://docs.microsoft.com/azure/cloud-adoption-framework/scenarios/wvd/design-area-resource-organization) for further information.

Below is a representation of the Azure resources and organization that can will be created with this reference implementation.

For the AVD shared resources deployment

![AVD Shared Resources Subscription](./media/avd-shared-resources.png "AVD Shared resources deployment")

For the AVD base deployment

![AVD Shared Resources Subscription](./media/avd-base.png "AVD base deployment")

The following table lists the Azure resources that can be deployed. Depending on selections some resources will be optional.

:page_with_curl: **Note:** The deployments will ask for a "Prefix" which will be included in all the deployed resources. The naming of resources is hard coded in the templates; however, this can be modified as required prior to deployment.

For the AVD shared resources deployment

Resource Name | Resource Type | Optional | Notes
---------|----------|---------|----------|
 rg-{Azure Region}-avd-shared-resources | Resource Group | Yes |  
 avdgallery-{Azure Region} | Azure compute gallery | Yes
 avdimagedefinition_{Image name}| Image Template | Yes
 avd-{unique-string}-shared| Key vault | Yes
 avd-uai-aib | Managed Identity | Yes
 avd-uai-deployScript | Managed Identity | Yes
 avd{unique string}shared | Storage account | Yes
 avdimagedefinition{?} | VM image definition | Yes

For the AVD base deployment

Resource Name | Resource Type | Optional | Notes
---------|----------|---------|----------|
 rg-{Azure Region}-avd-{Prefix}-network | Resource Group | Yes
 avdnsg-{Azure Region}-avd-{Prefix} | Network Security Group | Yes
 avdrt-{Azure Region}-avd-{Prefix}- | Route Table | Yes
 avdvnet-{Azure Region}-avd-{Prefix} | Virtual Network | Yes
 rg-{AzureRegion}-avd-{Prefix}-service-objects | Resource Group | No
 avdhp-{Prefix} | Host pool | No
 avddag-{Prefix} | Application group | No
 avdraag-{Prefix} | Application group | Yes
 avdkv-{uniquestring}-{Prefix} | Key vault | No
 avduai-fslogix | Managed identity | No
 avdpe-{uniquestring}-{Prefix}-vault | Private endpoint | Yes
 avd-{uniquestring}-{Prefix}-vault.nic.{uniquestring} | Regular Network Interface | Yes
 rg-{AzureRegion}-avd-{Prefix}-pool-compute | Resource Group | No
 avdas-{Prefix} | Availability set | No
 avdsh-{Prefix}-disk-os-{nn} | Disk | No
 avdsh-{Prefix}-nic-{nn} | Regular Network Interface | No
 avdsh-{Prefix}-{nn} | Disk | No
 rg-{AzureRegion}-avd-{Prefix}-pool-compute-storage | Resource Group | No
 avdfslogix{unique string} | Storage account | No
 avdfslogix{unique string}-file | Private endpoint | No
 avdfslogix{unique string}-file-nic.{unique string} | Private endpoint | No

## Next Steps

Continue to [Deploy Azure Virtual Desktop Landing Zone Accelerator](https://github.com/Azure/avdaccelerator/wiki/Deploy-AVD-Landing-Zone-Accelerator)
