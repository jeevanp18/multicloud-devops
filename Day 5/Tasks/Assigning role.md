   ## Assigning role in Azure Portal

### Step-by-Step: Assign in the Azure Portal

1. Open the target Management group, Subscription, Resource group, or Resource.
2. Select Access control (IAM) → Add → Add role assignment.
3. Role: Pick a built-in role (under Job function roles or Privileged administrator roles) or a custom role.
4. Members: Select the user, group, service principal, or managed identity; add an optional Description for audits.
5. Conditions (when shown): Add ABAC constraints—such as narrowing delegation for Owner/User Access Administrator/Role Based Access Control Administrator, or scoping storage data roles.
6. Assignment type (PIM, if licensed): Choose Active (permanent or time-bound) or Eligible (just-in-time activation; requires Microsoft Entra ID P2 or Governance).
7. Select Review + assign.
