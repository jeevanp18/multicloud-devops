# Google Cloud Platform Resource Hierarchy

All resources except for the highest resource in a hierarchy have exactly one parent. The hierarchy consists of the organization (root) at the top, followed by folders (optional) for grouping, and then projects, which contain the actual service resources like Compute Engine virtual machines and storage buckets.

Using a structured hierarchy offers the following advantages:

* **Ownership**: It binds the lifecycle of a resource to its immediate parent. Projects belong to the organization, not the individual employee who created them. If an employee leaves, the project remains active and secure.
* **Inheritance**: It provides attachment points for access control and organization policies, which flow down the hierarchy. You can grant roles at a high level (like the organization or a folder). These roles are inherited by all child resources, reducing the need to manually configure permissions for every individual project.

  <br/>

  ![How the resource hierarchy works](https://docs.cloud.google.com/static/resource-manager/img/cloud-hierarchy.svg)

<br/>

### The organization resource

The organization resource represents an entity (such as a company) and serves as the root node of the Google Cloud resource hierarchy. It provides the following key functions:

* The organization acts as the parent to all folder and project resources.
* Access control policies (such as Identity and Access Management (IAM) roles) and organization policies applied at this level are inherited by every resource in the organization.
* While not strictly required for all Google Cloud users, an organization resource is necessary to use specific Resource Manager features.

### The folder resource

* Used to group multiple projects.
* Can contain other folders (Nested Folders).
* Helps organize resources department-wise or team-wise
  
Example: Development, Testing, Production

### The project resource

The project resource is the fundamental organizing entity. Organization and folder resources can contain multiple projects. You need a project resource to use Google Cloud. It is essential for creating, enabling, and using all Google Cloud services, managing APIs, enabling billing, adding and removing collaborators, and managing permissions.

* Main container used to create and manage Google Cloud resources
* Used to enable APIs, manage billing and permissions
* Every service resource belongs to a project
  
Example: Project named dev-project

### Resources

* Actual cloud services created inside a project
* Examples: Virtual Machines, Storage Buckets, Databases and Virtual Networks
  
<br/>

> [!IMPORTANT]
> * Nested Folders: A folder inside another folder
> * IAM: Identity and Access Management; controls who can access resources and what they can do
> * Policy Inheritance: Permissions and policies applied at higher levels can be inherited by lower levels
> * Labels: Key-value pairs used to organize and identify resources**

<br/>

> [!TIP]
> company has:
> * Organization: ABC Company
> * Folder: IT Department
> * Nested Folder: Development
> * Project: Web Application
> * Resources: VM, Cloud Storage, Database
