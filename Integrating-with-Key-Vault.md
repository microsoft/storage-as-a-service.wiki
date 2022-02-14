To protect the application settings in the Static Web App, we recommend you integrate with Key Vault. This Wiki page describes the process of creating a Key Vault, configuring managed identity for the Static Web App to access the Key Vault, creating secrets, and referencing them in the Static Web App (SWA) configuration.

## Creating a Key Vault instance

When creating a Key Vault instance, it's recommended to create it in the same region as the SWA.

When configuring the access policy, select **Azure role-based access control**.

## Assigning a system assigned managed identity

> Note: You can also use a user assigned managed identity for the SWA, but that is beyond the scope of this guide.

1. In the Azure Portal, navigate to the Static Web App.
1. Select **Identity** from the left menu. You will see the status of the System Assigned managed identity.
1. Change the *Status* to **On**.
1. Select **Save** and **Yes**.
1. Once the system assigned managed identity is created, the new identity's *Object (principal) ID* will be shown.

## Configure access to Key Vault

While still in the system assigned managed identity page of the SWA:

1. Select **Azure role assignments**.
1. Select **+ Add role assignment**.
