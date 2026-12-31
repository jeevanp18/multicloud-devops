   # IAM (Identity and Access Management)

  ## What is IAM?
   ***"IAM (Identity and Access Management) is the security framework that verifies who or what is requesting access to your cloud environment and controls exactly what they are allowed to do."***


## Roles based access

* **Owner**: Full management control across the scope (* actions) plus the ability to assign roles in Azure RBAC. Keep assignments small (ideally via groups and time-bound elevation).

* **Contributor**: Can create, configure, and delete resources across the scope, but cannot manage RBAC role assignments or certain restricted actions (such as managing Azure Blueprints assignments or sharing image galleries).

* **Reader***: Control-plane read-only access (*/read) so users can inspect resources and configurations without modifying them.



## Job Function Roles and Privileged Administrator Roles

### Privileged Administrator Roles

***Microsoft flags a small set of roles as Privileged because they either grant unrestricted resource control or allow someone to assign RBAC roles (which lets them grant themselves Owner access):***

<br/>

* **Owner**  Full control over all resources plus the ability to assign RBAC roles.
* **Contributor** Full control to create and manage all resources, without the ability to assign roles.
* **User Access Administrator** Cannot manage resources directly, but can assign any RBAC role to any principal.
* **Role Based Access Control Administrator** Manages RBAC role assignments like User Access Administrator, but supports ABAC conditions to restrict which roles or principals can be assigned.
* **Reservations Administrator** Reads and manages all Azure reservations across a tenant.


### Job Function Roles

***These make up the vast majority of Azure's built-in roles and enforce the principle of least privilege by giving teams only what their specific job requires:***

<br/>

* **Virtual Machine Contributor** Manages VMs and their disks/extensions, without access to the underlying virtual network or storage account.
* **Network Contributor** Manages VNets, subnets, firewalls, and load balancers, without touching compute VMs.
* **Storage Account Contributor vs. Storage Blob Data Reader** Separates managing the storage account resource (control plane) from reading the files inside it (data plane).
