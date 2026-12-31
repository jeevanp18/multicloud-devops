# Azure built-in roles

<br/>

## Privileged

<br/>

| Built-in role | Description | 	ID |
| -------------- | ------------ | --------- | 
| Contributor | 	Grants full access to manage all resources, but does not allow you to assign roles in Azure RBAC, manage assignments in Azure Blueprints, or share image galleries.	| `b24988ac-6180-42a0-ab88-20f7382dd24c` |
| Owner |	Grants full access to manage all resources, including the ability to assign roles in Azure RBAC. | 	`8e3af657-a8ff-443c-a75c-2fe8c4bcb635` |
| Reservations Administrator | 	Lets one read and manage all the reservations in a tenant	| `a8889054-8d42-49c9-bc1c-52486c10e7cd` |
| Role Based Access Control Administrator |	Manage access to Azure resources by assigning roles using Azure RBAC. This role does not allow you to manage access using other ways, such as Azure Policy. |	`f58310d9-a9f6-439a-9e8d-f62e7b41a168` |
| User Access Administrator	| Lets you manage user access to Azure resources.	| `18d7d88d-d35e-4fb5-a5c3-7773c20a72d9` |

<br/>


## General

| Built-in role	| Description |	ID | 
| -------------- | ----------- | ------------- |
| Reader |	View all resources, but does not allow you to make any changes. |	`acdd72a7-3385-48ef-bd42-f606fba81ae7` |

<br/>

## Compute

| Built-in Role | Description | Role Definition ID |
|---|---|---|
| [Azure Arc VMware VM Contributor](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/compute#azure-arc-vmware-vm-contributor) | Perform all VM actions. | `b748a06d-6150-4f8a-aaa9-ce3940cd96cb` |
| [Azure Batch Account Contributor](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/compute#azure-batch-account-contributor) | Manage all Batch resources, including accounts, pools and jobs. | `29fe4964-1e60-436b-bd3a-77fd4c178b3c` |
| [Azure Batch Account Reader](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/compute#azure-batch-account-reader) | View all Batch resources, including pools and jobs. | `11076f67-66f6-4be0-8f6b-f0609fd05cc9` |
| [Azure Batch Data Contributor](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/compute#azure-batch-data-contributor) | Manage Batch pools and jobs but not modify accounts. | `6aaa78f1-f7de-44ca-8722-c64a23943cae` |
| [Azure Batch Job Submitter](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/compute#azure-batch-job-submitter) | Submit and manage jobs in the Batch account. | `48e5e92e-a480-4e71-aa9c-2778f4c13781` |
| [Classic Virtual Machine Contributor](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/compute#classic-virtual-machine-contributor) | Manage classic virtual machines, excluding access to connected networks and storage accounts. | `d73bb868-a0df-4d4d-bd69-98a00b01fccb` |
| [Compute Fleet Contributor](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/compute#compute-fleet-contributor) | Manage Compute Fleet resources. | `2bed379c-9fba-455b-99e4-6b911073bcf2` |
| [Compute Gallery Artifacts Publisher](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/compute#compute-gallery-artifacts-publisher) | Publish gallery artifacts. | `85a2d0d9-2eba-4c9c-b355-11c2cc0788ab` |
| [Compute Gallery Image Reader](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/compute#compute-gallery-image-reader) | Read gallery images. | `cf7c76d2-98a3-4358-a134-615aa78bf44d` |
| [Compute Gallery Sharing Admin](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/compute#compute-gallery-sharing-admin) | Share galleries with other subscriptions, tenants or publicly. | `1ef6a3be-d0ac-425d-8c01-acb62866290b` |
| [Compute Limit Operator](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/compute#compute-limit-operator) | Read and manage compute limits. | `980cf6f7-edec-4fd1-8e9e-28f70b1d5258` |
| [Data Operator for Managed Disks](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/compute#data-operator-for-managed-disks) | Upload, read and export managed disk and snapshot data. | `959f8984-c045-4866-89c7-12bf9737be2e` |
| [Desktop Virtualization Application Group Contributor](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/compute#desktop-virtualization-application-group-contributor) | Manage Desktop Virtualization Application Groups. | `86240b0e-9422-4c43-887b-b61143f32ba8` |
| [Desktop Virtualization Application Group Reader](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/compute#desktop-virtualization-application-group-reader) | Read Desktop Virtualization Application Groups. | `aebf23d0-b568-4e86-b8f9-fe83a2c6ab55` |
| [Desktop Virtualization Contributor](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/compute#desktop-virtualization-contributor) | Manage Desktop Virtualization resources. | `082f0a83-3be5-4ba1-904c-961cca79b387` |
| [Desktop Virtualization Host Pool Contributor](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/compute#desktop-virtualization-host-pool-contributor) | Manage Desktop Virtualization Host Pools. | `e307426c-f9b6-4e81-87de-d99efb3c32bc` |
| [Desktop Virtualization Host Pool Reader](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/compute#desktop-virtualization-host-pool-reader) | Read Desktop Virtualization Host Pools. | `ceadfde2-b300-400a-ab7b-6143895aa822` |
| [Desktop Virtualization Power On Contributor](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/compute#desktop-virtualization-power-on-contributor) | Start virtual machines through Azure Virtual Desktop. | `489581de-a3bd-480d-9518-53dea7416b33` |
| [Desktop Virtualization Power On Off Contributor](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/compute#desktop-virtualization-power-on-off-contributor) | Start and stop virtual machines through Azure Virtual Desktop. | `40c5ff49-9181-41f8-ae61-143b0e78555e` |
| [Desktop Virtualization Reader](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/compute#desktop-virtualization-reader) | Read Desktop Virtualization resources. | `49a72310-ab8d-41df-bbb0-79b649203868` |
| [Desktop Virtualization Session Host Operator](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/compute#desktop-virtualization-session-host-operator) | Operate Desktop Virtualization Session Hosts. | `2ad6aaab-ead9-4eaa-8ac5-da422f562408` |
| [Desktop Virtualization User](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/compute#desktop-virtualization-user) | Use applications in an application group. | `1d18fff3-a72a-46b5-b4a9-0b38a3cd7e63` |
| [Desktop Virtualization User Session Operator](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/compute#desktop-virtualization-user-session-operator) | Operate Desktop Virtualization user sessions. | `ea4bfff8-7fb4-485a-aadd-d4129a0ffaa6` |
| [Desktop Virtualization Virtual Machine Contributor](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/compute#desktop-virtualization-virtual-machine-contributor) | Create, delete, update, start and stop virtual machines. Preview role. | `a959dbd1-f747-45e3-8ba6-dd80f235f97c` |
| [Desktop Virtualization Workspace Contributor](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/compute#desktop-virtualization-workspace-contributor) | Manage Desktop Virtualization Workspaces. | `21efdde3-836f-432b-bf3d-3e8e734d4b2b` |
| [Desktop Virtualization Workspace Reader](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/compute#desktop-virtualization-workspace-reader) | Read Desktop Virtualization Workspaces. | `0fa44ee9-7a7d-466b-9bb2-2bf446b1204d` |
| [Disk Backup Reader](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/compute#disk-backup-reader) | Allow backup vaults to perform disk backups. | `3e5e47e6-65f7-47ef-90b5-e5dd4d455f24` |
| [Disk Pool Operator](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/compute#disk-pool-operator) | Manage disks added to a disk pool. | `60fc6e62-5479-42d4-8bf4-67625fcc2840` |
| [Disk Restore Operator](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/compute#disk-restore-operator) | Allow backup vaults to perform disk restores. | `b50d9833-a0cb-478e-945f-707fcc997c13` |
| [Disk Snapshot Contributor](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/compute#disk-snapshot-contributor) | Manage disk snapshots for backup vaults. | `7efff54f-a5b4-42b5-a1c5-5411624893ce` |
| [Quantum Workspace Data Contributor](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/compute#quantum-workspace-data-contributor) | Create, read and modify jobs and workspace data. Preview role. | `c1410b24-3e69-4857-8f86-4d0a2e603250` |
| [Virtual Machine Administrator Login](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/compute#virtual-machine-administrator-login) | View virtual machines and log in as administrator. | `1c0163c0-47e6-4577-8991-ea5c82e286e4` |
| [Virtual Machine Contributor](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/compute#virtual-machine-contributor) | Create and manage VMs, disks, software and local user accounts. Cannot assign Azure RBAC roles or manage connected networks and storage accounts. | `9980e02c-c2be-4d73-94e8-173b1dc7cf3c` |
| [Virtual Machine Data Access Administrator (Preview)](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/compute#virtual-machine-data-access-administrator-preview) | Manage VM login role assignments using an ABAC condition. | `66f75aeb-eabe-4b70-9f1e-c350c4c9ad04` |
| [Virtual Machine Local User Login](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/compute#virtual-machine-local-user-login) | View VMs and log in as a configured local user on an Arc server. | `602da2ba-a5c2-41da-b01d-5360126ab525` |
| [Virtual Machine User Login](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/compute#virtual-machine-user-login) | View virtual machines and log in as a regular user. | `fb879df8-f326-4884-b1cf-06f3ad86be52` |
| [VM Restore Operator](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/compute#vm-restore-operator) | Create and delete resources during VM restore. Preview role. | `dfce8971-25e3-42e3-ba33-6055438e3080` |
| [Windows 365 Network Interface Contributor](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/compute#windows-365-network-interface-contributor) | Provision network resources and connect Microsoft-hosted VMs to network interfaces. | `1f135831-5bbe-4924-9016-264044c00788` |
| [Windows 365 Network User](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/compute#windows-365-network-user) | Read virtual networks and connect to designated virtual networks. | `7eabc9a4-85f7-4f71-b8ab-75daaccc1033` |
| [Windows Admin Center Administrator Login](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/compute#windows-admin-center-administrator-login) | Manage the operating system of a resource through Windows Admin Center as an administrator. | `a6333a3e-0164-44c3-b281-7a577aff287f` |

<br/>

## Networking

| Built-in role | Description | ID |
|---|---|---|
| Azure Front Door Domain Contributor | For internal use within Azure. Can manage Azure Front Door domains, but can't grant access to other users. | 0ab34830-df19-4f8c-b84e-aa85b8afa6e8 |
| Azure Front Door Domain Reader | For internal use within Azure. Can view Azure Front Door domains, but can't make changes. | 0f99d363-226e-4dca-9920-b807cf8e1a5f |
| Azure Front Door Profile Reader | Can view AFD standard and premium profiles and their endpoints, but can't make changes. | 662802e2-50f6-46b0-aed2-e834bacc6d12 |
| Azure Front Door Secret Contributor | For internal use within Azure. Can manage Azure Front Door secrets, but can't grant access to other users. | 3f2eb865-5811-4578-b90a-6fc6fa0df8e5 |
| Azure Front Door Secret Reader | For internal use within Azure. Can view Azure Front Door secrets, but can't make changes. | 0db238c4-885e-4c4f-a933-aa2cef684fca |
| CDN Endpoint Contributor | Can manage CDN endpoints, but can't grant access to other users. | 426e0c7f-0c7e-4658-b36f-ff54d6c29b45 |
| CDN Endpoint Reader | Can view CDN endpoints, but can't make changes. | 871e35f6-b5c1-49cc-a043-bde969a0f2cd |
| CDN Profile Contributor | Can manage CDN and Azure Front Door standard and premium profiles and their endpoints, but can't grant access to other users. | ec156ff8-a8d1-4d15-830c-5b80698ca432 |
| CDN Profile Reader | Can view CDN profiles and their endpoints, but can't make changes. | 8f96442b-4075-438f-813d-ad51ab4019af |
| Classic Network Contributor | Lets you manage classic networks, but not access to them. | b34d265f-36f7-4a0d-a4d4-e158ca92e90f |
| DNS Zone Contributor | Lets you manage DNS zones and record sets in Azure DNS, but does not let you control who has access to them. | befefa01-2a29-4197-83a8-272ff33ce314 |
| Network Contributor | Lets you manage networks, but not access to them. This role does not grant you permission to deploy or manage Virtual Machines. | 4d97b98b-1d4f-4787-a291-c67834d212e7 |
| Private DNS Zone Contributor | Lets you manage private DNS zone resources, but not the virtual networks they are linked to. | b12aa53e-6015-4669-85d0-8515ebb3ae7f |
| Traffic Manager Contributor | Lets you manage Traffic Manager profiles, but does not let you control who has access to them. | a4b10055-b0c7-44c2-b00f-c7b5b3550cf7 |
