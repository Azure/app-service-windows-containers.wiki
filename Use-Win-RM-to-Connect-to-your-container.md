# Using Win-RM to connect to your container

You can make use of Win-RM to connect to your windows container on Azure App Service, without having to pre-configure your container, in order to manage or troubleshoot their application.

> **Warning**: Win-RM must be a part of your base image of your application to work.  Win-RM is not included in Windows Nano Server base images.

## Enable Windows Remote Management in the Azure Portal

1. Browse to the [Azure Portal](https://portal.azure.com)
1. Browse to your **App Service Application**
1. Under **Development Tools** select **Win-RM**
1. Set the switch to **On** and click **Save**
![Win-RM Settings][1]
1. Go back to the application **overview** and **Restart** your application

## Connect to Container Using Azure PowerShell

These steps can be performed in a PowerShell session in which you have installed the [Azure PowerShell CmdLets](https://docs.microsoft.com/powershell/azure/overview) or in the [Azure Cloud Shell](https://docs.microsoft.com/azure/cloud-shell/overview)

```PowerShell
Enter-AzureRmWebAppContainerPSSession -ResourceGroupName <Resource Group Name> -Name <Application Name>
```

![Win-RM Session in Azure Cloud Shell][2]

## Connect to Container Using PowerShell

Copy PowerShell snippet from the Win-RM Settings pane referenced earlier when you enabled the feature and paste into a new PowerShell session running as Administrator.
![Win-RM Session in local PowerShell][3]

<!--Image references-->
[1]: ./media/use-win-rm-to-connect-to-your-container/Win-RM_Settings.png
[2]: ./media/use-win-rm-to-connect-to-your-container/Win-RM_Session.png
[3]: ./media/use-win-rm-to-connect-to-your-container/Win-RM_PowerShellSession.png