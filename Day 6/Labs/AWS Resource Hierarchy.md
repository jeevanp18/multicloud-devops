# AWS Organization Structure

## Terminology and concepts for AWS Organizations
<br/>

![Terminology and concepts for AWS Organizations](https://docs.aws.amazon.com/images/organizations/latest/userguide/images/AccountOuDiagram.png)


## Organization structure

### Organization

*An organization is a collection of AWS accounts that you can manage centrally and organize into a hierarchical, tree-like structure with a root at the top and organizational units nested under the root. Each account can be directly in the root, or placed in one of the OUs in the hierarchy.*


**Each organization consists of:**

* A management account
* Zero or more member accounts
* Zero or more organizational units (OUs)
* Zero or more policies.

**An organization has the functionality that is determined by the feature set that you enable.**

### Root

*An administrative root (root) is contained in the management account and is the starting point for organizing your AWS accounts. The root is the top-most container in your organization’s hierarchy. Under this root, you can create organizational units (OUs) to logically group your accounts and organize these OUs into a hierarchy that best matches your needs.*


### Organizational unit (OU)

*An organizational unit (OU) is a group of AWS accounts within an organization. An OU can also contain other OUs enabling you to create a hierarchy. For example, you can group all accounts that belong to the same department into a departmental OU. Similarly, you can group all accounts running security services into a security OU.*


### AWS account


*An AWS account is a container for your AWS resources. You create and manage your AWS resources in an AWS account, and the AWS account provides administrative capabilities for access and billing.*

*Using multiple AWS accounts is a best practice for scaling your environment, as it provides a billing boundary for costs, isolates resources for security, gives flexibility or individuals and teams, in addition to being adaptable for new processes.*


### Management account

*A management account is the AWS account you use to create your organization. From the management account, you can do the following:*

* Create other accounts in your organization

* Invite and manage invitations for other accounts to join your organization

* Designate delegated administrator accounts

* Remove accounts from your organization

* Attach policies to entities such as roots, organizational units (OUs), or accounts within your organization

* Enable integration with supported AWS services to provide service functionality across all of the accounts in the organization.

The management account is the ultimate owner of the organization, having final control over security, infrastructure, and finance policies. This account has the role of a payer account and is responsible for paying all charges accrued by the accounts in its organization.



### Member account

*A member account is an AWS account, other than the management account, that is part of an organization. From the management account, you can create member accounts in the organization and invite existing accounts to join the organization. You also can apply policies to member accounts. Creating member accounts and inviting existing accounts to join the organization can be done only from the management account, not from a delegated administrator account.*

<br/>

> [!IMPORTANT] 
> * Organization Root = Top-level container
> * Management Account = Controls the organization
> * OU = Groups multiple accounts
> * Nested OU = OU inside another OU
> * Member Account = Individual AWS account
> * Policies = Control permissions and actions

<br/>

### AWS Organizations:

1. A service used to centrally manage multiple AWS accounts.

2. Consolidated Billing: Combines bills of all member accounts into one management account bill.

3. Service Control Policies (SCPs): Used to control the maximum permissions available to member accounts.

4. Policy Inheritance: Policies applied at the Root are inherited by OUs and member accounts. Policies applied to an OU affect its child OUs and accounts.

5. Account Management: You can create, invite, remove and manage member accounts.

6. Centralized Management: Manage multiple AWS accounts from one place.

7. Delegated Administrator: A member account can be assigned responsibility to manage specific AWS services for the organization.
