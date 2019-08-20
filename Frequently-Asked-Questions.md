1. Are there plans to roll this feature out to additional regions?

As we expand the public preview capacity additional regions will be added to those that are currently available (West US, East US, West Europe, North Europe, East Asia and East Australia), post preview availability will be expanded to all regions

1. Are Windows Containers available in App Service Environments (ASE)?

No, not in the current preview.  Windows Container support will come to ASE in the future.

1. Will Windows Containers support mounting Azure File Storage?

Customers can use the Azure Storage SDK to access Azure Files from within the container and customers can also [serve content from a mounted Azure Files share](Serve-content-from-Azure-Files)

1. Can I host Windows Code and Windows Container Apps in the Same App Service Plan?

No, Windows Container Apps can only be hosted in App Service Plans which use the Premium Container SKU, therefore you cannot mix code and container applications in the same App Service Plan.  [App Service Pricing](https://azure.microsoft.com/en-us/pricing/details/app-service/windows/)

1. Can I host Windows Code and Windows Containers Apps in the Same Resource Group?

No, you cannot host Windows Code and Windows Container Apps in the same Resource Group.

1. Can I host Windows Apps (Code and/or container) in the same Resource Group as Linux Apps (Code and/or container)?

No, you cannot mix Windows and Linux apps in the same region.