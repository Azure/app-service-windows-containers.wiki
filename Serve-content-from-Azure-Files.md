This guide shows how to serve static content in App Service on Linux by using Azure Storage. Benefits include secured content, content portability, access to multiple apps, and multiple transferring methods. In this guide, you learn how to serve content on Azure Storage by configuring custom storage.

Prerequisites
- [An existing Windows Container app in Azure App Service](https://docs.microsoft.com/azure/app-service/app-service-web-get-started-windows-container)
- [Azure CLI](https://docs.microsoft.com/cli/azure/install-azure-cli) (2.0.46 or later).
- [Create Azure file share](https://docs.microsoft.com/azure/storage/files/storage-how-to-use-files-cli)

**Note**

**Azure Files is non-default storage and billed separately, not included with the web app.**

[Upload files to Azure File share](https://docs.microsoft.com/azure/storage/files/storage-files-deployment-guide)

Link storage to your web app (preview)
Caution

Linking an existing directory in a web app to a storage account will delete the directory contents. If you are migrating files for an existing app, make a backup of your app and its content before you begin.

To mount a storage account to a directory in your App Service app, you use the az webapp config storage-account add command. Storage Type can be AzureBlob or AzureFiles. You use AzureBlob for this container.

Azure CLI

Copy
az webapp config storage-account add --resource-group <group_name> --name <app_name> --custom-id <custom_id> --storage-type AzureBlob --share-name <share_name> --account-name <storage_account_name> --access-key "<access_key>" --mount-path <mount_path_directory>
You should do this for any other directories you want to be linked to a storage account.

Verify
Once a storage container is linked to a web app, you can verify this by running the following command:

Azure CLI

Copy
az webapp config storage-account list --resource-group <group_name> --name <app_name>