Pre-Requisites:

* [Visual Studio 2017 with .Net Core and Azure workloads installed](https://visualstudio.microsoft.com/vs/)
* [Docker for Windows](https://www.docker.com/products/docker)
* [Docker Hub Account](https://hub.docker.com/?next=https%3A%2F%2Fhub.docker.com%2F) or an [Azure Container Registry](https://docs.microsoft.com/azure/container-registry/)

1. Create a new or open an existing ASP.Net Web Forms application in Visual Studio 2017
2. Select the **Web Forms project**, **right click** on the project in solution explorer and select **Add Container Orchestration Support**, choose **Docker Compose**.  If you do not see this option check that you have the .Net Core workload installed with the Visual Studio Installer

Add Docker Support to existing project

3. Visual Studio will have created a new docker-compose project and added a [Dockerfile](https://docs.microsoft.com/virtualization/windowscontainers/manage-docker/manage-windows-dockerfile) to the Web Forms Project.  Open the **Dockerfile**:

```Dockerfile
FROM microsoft/aspnet:4.7.1-windowsservercore-1709
ARG source
WORKDIR /inetpub/wwwroot
COPY ${source:-obj/Docker/publish} .
```

4. Change the **FROM** argument in the Dockerfile to point to a Windows Server 2016 Core base image from the [Long Term Servicing Channel](https://docs.microsoft.com/en-us/windows-server/get-started/semi-annual-channel-overview#long-term-servicing-channel-ltsc).  Should you wish to publish a .Net Core application in a Windows Container, use a Windows Server 2016 Nano base image from the Long Term Servicing Channel.  We cache certain images as listed in the announcement blog post to enable faster container deployment, for example here specify **microsoft/aspnet:4.7.2-windowsservercore-ltsc2016**:

```Dockerfile
FROM microsoft/aspnet:4.7.2-windowsservercore-ltsc2016`
```

5. **Build** the project.
6. Select the Web Application and right click **Publish**.
7.As we are publishing the application in a container we need to publish to a Container Registry.  Visual Studio 2017 enables the publishing of containers to an Azure Container Registry, a private registry or Docker Hub.  In this example we’re going to publish to Docker Hub, so select **Container Registry**, then choose **Docker Hub** and click **Publish**:
![Publish in Visual Studio](https://msdnshared.blob.core.windows.net/media/2018/08/publish-466x350.png)
8. When prompted enter your **Docker Hub account username and password** and click **Save**
Once published take a note of the container image name and tag from the Output window. 
![Output of Publish Operation](https://msdnshared.blob.core.windows.net/media/2018/08/publishoutput-1024x137.png)
10. Go to the **[Azure portal]**(https://portal.azure.com) and sign in with your Azure subscription credentials
11. Choose to **Create a resource** in the upper left-hand corner of the Azure portal.
12. In the search box above the list of Azure Marketplace resources, search for and select **Web App for Containers**.
13. Provide an app name, such as WindowsContainerHelloWorld, accept the defaults to create a new resource group, and click **Windows (Preview)** in the **OS** box.

Create Web App For Windows Containers application
14. Create an App Service plan by clicking **App Service plan/Location** > **Create new**. Give the new plan a name, accept the defaults, and click **OK**

Create Windows Container App Service Plan
15. Click **Configure container**, type the username/image:tag that you noted in the output window earlier, for example, mydockerhub/myimage:latest in **Image and optional tag**, and click **OK**.

16. Click **Create** and wait for Azure to create the required resources, you will be notified when the operation completes.  Click **Go to** resource in the notification box.

17. In the application overview click **Browse**, you will see a page showing the container is starting up
![Web App Starting](https://msdnshared.blob.core.windows.net/media/2018/08/app-starting-new-300x192.png)
18. **Refresh** the page after a few minutes and you will see your ASP.Net Web Forms application running!
![Running web app](https://msdnshared.blob.core.windows.net/media/2018/08/Helloworldsite-300x233.png)