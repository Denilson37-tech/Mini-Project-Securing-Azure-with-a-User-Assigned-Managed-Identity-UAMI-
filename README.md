# Mini-Project-Securing-Azure-with-a-User-Assigned-Managed-Identity-UAMI-
Give an Azure service a secure identity so it can access a resource without using passwords.


I have an Azure resource, for example a Storage Account. Normally, apps or users would need passwords to access it, which is risky.

My task was to create a special identity for a service, a User Assigned Managed Identity, that can access the resource securely and without credentials.

Step 1: Create the Managed Identity

Go to Azure Portal, search for Managed Identities, choose User Assigned, and click Create

Fill in the details
Name: TestUAMI
Resource group: IAM-MiniProj-RG
Region: same as the resource

Click Review + Create then Create

Step 2: Assign the Identity to the Resource

Go to the resource (Storage Account, VM, or Key Vault)

Click Access Control (IAM) then Add role assignment

Role: Reader or Contributor

Assign access to: Managed identity and select TestUAMI

Click Review + assign


Step 3: Test the Managed Identity

Open Cloud Shell in the Azure Portal (top-right)

Choose Bash

Run

az identity show --name TestUAMI --resource-group IAM-MiniProj-RG


Test access to the resource


Duties and Roles Performed

Created a Managed Identity and provisioned a secure service identity
Assigned a Role to apply least privilege access to a resource
Tested Access to verify the identity works without credentials
Documented the project to create clear evidence for GitHub portfolio

Why This Practice is Important

Secure access without credentials so there is less risk of leaks
Least privilege ensures only necessary access is given
Hands-on IAM skills show I can manage identities, assign roles, and test access
Audit and verification proves I can validate permissions and not just assign them.

