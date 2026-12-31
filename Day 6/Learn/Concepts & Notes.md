# Azure Resource Manager (ARM)

## What is Azure Resource Manager (ARM)
  ***Azure Resource Manager is the deployment and management service for Azure. It provides a management layer that helps you to create, update, and delete resources in your Azure account. You use management features like access control, locks, and tags to secure and organize your resources after deployment.***



The following diagram shows the role that Resource Manager plays during Azure requests:

![Azure Resource Manager](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/media/overview/consistent-management-layer.png)


## Main Functions:
* Create: Create Azure resources
* Update: Make changes to existing resources
* Delete: Remove unwanted resources
* Access Control: Manage user permissions
* Locks: Prevent accidental deletion or modification
* Tags: Organize resources using labels


*Example: Using Azure Resource Manager, we can create and manage Virtual Machines, Storage Accounts and Resource Groups*


## Azure Resource Manager – Terminology

1. Resource: Any manageable item in Azure, such as VM, Storage Account, Database or Virtual Network
2. Resource Group: A container used to group and manage related Azure resources
3. Resource Provider: A service that provides Azure resources
Example: Microsoft.Compute, Microsoft.Storage
4. Declarative Syntax: Defines what resources we want to create without specifying step-by-step commands
5. ARM Template: A JSON file used to create and deploy Azure resources automatically
6. Bicep File: A file used to define and deploy Azure infrastructure using simple code
7. Extension Resource: A resource that adds extra functionality or permissions to another resource

Example: Role Assignment
> [!NOTE]
> Remember:
> * ARM Template = JSON format
> * Bicep = Bicep language
> * Resource Provider = Provides Azure services


## Benefits of using Resource Manager


* Easy Management: Manage multiple Azure resources from one place
* Template Deployment: Create resources using ARM templates instead of manual steps
* Consistent Deployment: Deploy resources in the same way whenever required
* Dependency Management: Creates resources in the correct order
* Access Control: Manage user permissions using RBAC
* Resource Organization: Organize resources using Tags



## Scope in Azure
  ***Scope means the level at which we apply management settings, policies and permissions in Azure.***

Azure provides four levels of management scope: management groups, subscriptions, resource groups, and resources. The following diagram visualizes these layers:

![](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/media/overview/scope-levels.png)

### Azure has 4 levels of scope:


1. Management Group  : Manages multiple subscriptions 
2. Subscription        : Manages all resource groups inside a subscription
3. Resource Group    : Manages related resources inside a resource group 
4. Resource          : Manages an individual resource like VM or Storage Account 


### Scope Inheritance : 
  ***Inheritance means settings applied at a higher level automatically apply to lower levels***


## Example:
* Policy at Subscription level → Applies to all Resource Groups and their resources
* Policy at Resource Group level → Applies only to that Resource Group and its resources
Other Resource Groups will not be affected


> [!IMPORTANT]
> Management Group → Subscription → Resource Group → Resource


# Microsoft Entra

## What is Microsoft Entra?

***Microsoft Entra is a family of identity and network access products that helps organizations implement a Zero Trust security strategy. Use Microsoft Entra to verify identities, validate access conditions, check permissions, encrypt connection channels, and monitor for compromise across your environment. Microsoft Entra also integrates with Security Copilot to help investigate identity risks and troubleshoot access issues using AI.***
