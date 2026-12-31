 # Microsoft Azure Subscription

## 1. What is an Azure Subscription?

* **Definition**: A logical container used to provision, manage, and pay for Azure resources (like Virtual Machines, Databases, and Storage).
* **Billing Boundary**: Every Azure resource belongs to one subscription, and all usage within it is billed together on a single invoice.
* **Access Boundary**: It acts as a security barrier where you apply Role-Based Access Control (RBAC) to decide who can create, modify, or view resources.
* **Quota Boundary**: Azure enforces service limits (e.g., max number of Virtual Machines or cores) at the subscription level.


## 2. Azure Organizational Hierarchy

To understand where a subscription sits, look at the 4-level Azure management hierarchy (top to bottom):
<br/>

1. Management Groups: Containers that hold multiple subscriptions to apply unified governance and policies across an organization.
2. Subscriptions: The billing and access units linked to a specific Microsoft Entra ID (formerly Azure AD) tenant.
3. Resource Groups: Logical folders inside a subscription that group related resources for an application (e.g., grouping a web server, database, and network together).
4. Resources: The actual cloud services you create and use (e.g., a Virtual Machine, Storage Account, or SQL Database).


## 3. Common Types of Azure Subscriptions


| Subscription Type | Best For | Key Features |
|---|---|---|
| **Free Account** | Beginners & Students | Includes $200 USD (or local equivalent) credit for 30 days, plus 12 months of popular free services. |
| **Pay-As-You-Go (PAYG)** | Individuals & Small Teams | Charged monthly only for the exact resources you consume; no upfront commitment. |
| **Enterprise Agreement (EA)** | Large Organizations | Custom pricing, upfront monetary commitment, and centralized billing across many departments. |
| **Visual Studio (MSDN)** | Developers | Monthly Azure credits included with a Visual Studio subscription for development and testing environments. |
| **Azure for Students** | Verified Students | No credit card required; includes $100 credit for 12 months and free developer tools. |



## Role Assignment

### Scope & Inheritance

Because scopes form a parent-child hierarchy, assigning a role higher up flows downward automatically:
<br/>
1. Management Group (broadest)
2. Subscription
3. Resource Group
4. Resource (narrowest, e.g., one VM or storage account)

***Example: Assigning 'Reader' on a subscription lets someone view everything in it, while assigning 'Contributor' on one resource group lets them manage resources only inside that group.***


### Essential Built-In Roles to Know

| Role | What It Grants | Can Assign Roles? |
|---|---|---|
| Owner | Full access to manage all resources. | Yes |
| Contributor | Full access to manage resources (with some exceptions like sharing galleries). | No |
| Reader | View-only access to resources. | No |
| User Access Administrator | Manages user access to Azure resources. | Yes |
| Role Based Access Control Administrator | Assigns and manages Azure RBAC roles (can be constrained with conditions). | Yes |



## How to Create a Role Assignment (Portal)

1. Open the target Subscription, Resource Group, or Resource.
2. Go to Access control (IAM) → Add → Add role assignment.
3. Pick the Role (job function or privileged role).
4. Select the Members (security principal).
5. Optionally set Conditions or Assignment type (e.g., eligible/time-bound via PIM if licensed).
6. Review + assign.

