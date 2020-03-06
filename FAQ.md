# Azure IoT Device Workbench FAQ

## Table of Contents

### General
* [Does VS Code Insider version work?](#does-vs-code-insider-version-work)
* [How to setup Proxy?](#how-to-setup-proxy)

### IoT Plug and Play <sup>preview</sup>
* [What is the minimal required device C SDK version need for IoT Plug and Play?](#what-is-the-minimal-required-device-c-sdk-version-need-for-iot-plug-and-play)
* [Why do I get `400` error when running an IoT Plug and Play application?](#why-do-i-get-400-error-when-running-an-iot-plug-and-play-application)
* [Why do I get "No usable version of the libssl was found" when generating device code in Ubuntu?](#why-do-i-get-no-usable-version-of-the-libssl-was-found-when-generating-device-code-in-ubuntu)

### Embedded Linux <sup>preview</sup>

* [How does cross-compiling work in a container?](#how-does-cross-compiling-work-in-a-container)
* [When creating a new project, why I get warning "The project is open in Docker container now..."?](#when-creating-a-new-project-why-i-get-warning-the-project-is-open-in-docker-container-now)
* [How can I re-install the device container if it has been messed up?](#how-can-i-re-install-the-device-container-if-it-has-been-messed-up)
* [How to customize the container to include other apps, libraries and packages?](#how-to-customize-the-container-to-include-other-apps-libraries-and-packages)

### Arduino

* [MXChip IoT DevKit FAQs](https://microsoft.github.io/azure-iot-developer-kit/docs/faq/)
* [How can I find more samples for the devices?](#how-can-i-find-more-samples-for-the-devices)
* [How to provision Azure services within VS Code?](#how-to-provision-azure-services-within-vs-code)

## FAQ

### General

#### Does VS Code Insider version work?

We only tested and verified everything is working on the stable version. So the insider version might or might not be working.

#### How to setup Proxy?

You can find the vscode Proxy setting by select **File -> Preferences -> Settings** from menu. Then select **Application -> Proxy** section as below.

[[/images/faq/vscode-proxy.png|vscode proxy]]

Please input your http/https proxy in the proxy box. For example: http://_server_ip_:_port number_.

Make sure you select **override** in Proxy Support drop down list which is the default selection.

> Note:
> -  Now vscode only allow you input http proxy, if you want to use socks 5 Proxy you need to set it in your OS proxy settings.

### IoT Plug and Play <sup>preview</sup>

#### What is the minimal required device C SDK version need for IoT Plug and Play

Depends how you include the Azure IoT Device C SDK in your project

* Source code: since the IoT Plug and Play is in public preview, you need to clone the [public-preview](https://github.com/Azure/azure-iot-sdk-c/tree/public-preview) branch of the device SDK.
* Vcpkg: you can use `vcpkg list` to view the version of installed device C SDK. The `azure-iot-sdk-c` version should be equal to or above `2019-11`.

#### Why do I get `400` error when running an IoT Plug and Play application?

If you get `400` error when running an IoT Plug and Play application like:

> Info: DigitalTwin Client Core: Processing callback for reported state update.  status=400

Make sure the IoT Hub is created in the North Europe, Central US, and Japan East regions. These are the only [available regions](https://docs.microsoft.com/azure/iot-pnp/overview-iot-plug-and-play#regional-availability) for IoT Plug and Play public preview.

#### Why do I get "No usable version of the libssl was found" when generating device code in Ubuntu?

If you get error of no usable version of the libssl found when generating device code in Ubuntu:

> ...
> No usable version of the libssl was found
> [IoT Plug and Play] generate PnP device code failed.

This is because you may run Ubuntu version above 19.04, which by default it installed `libssl` version 1.1.1 or above. The code-gen requires `libssl` version 1.0.x. To solve it, you need to install the older version instead:

```bash
wget http://archive.ubuntu.com/ubuntu/pool/main/o/openssl1.0/libssl1.0.0_1.0.2n-1ubuntu6_amd64.deb
sudo dpkg -i libssl1.0.0_1.0.2n-1ubuntu6_amd64.deb
```

### Embedded Linux <sup>preview</sup>

#### How does cross-compiling work in a container?

Cross-compiling in a container is based on [VS Code Remote](https://code.visualstudio.com/docs/remote/containers).

#### When creating a new project, why I get warning "The project is open in Docker container now..."?

If you are already in a project window opened and run command **Azure IoT Device Workbench: Create Project...** from this window. You will get the warning message **"The project is open in a Docker container now, open a new window and run this command again."**

![Create new project warning](https://github.com/microsoft/vscode-iot-workbench/blob/master/docs/images/faq/create-new-project-warning.png)

When you see the left bottom status bar with "Dev Container:", it means everything is running in a container instead of your local machine. Currently it is a restriction of the VS Code Remote that you can not spin up a new dev container directly from one existing container. That's why you have to do it manually.

#### How can I re-install the device container if it has been messed up?

Since all changes happen in the dev container, you can delete the entire container in Docker. Next time when you creating the new project, the Device Workbench will set up a new clean container for you. But make sure you have everything done in the container saved.

A simple way in lieu of using Docker CLI command is to use Docker extension within VS Code. Just by searching and installing in VS Code marketplace, then find the container you want to delete, right click on it and select **Remove Container**.

![Delete container](https://github.com/microsoft/vscode-iot-workbench/blob/master/docs/images/faq/remove-container.png)

#### How to customize the container to include other apps, libraries and packages?

We are actively working on making customizing the container so that you can easily include libraries and packages to make your own device specific container.

Currently in order to do that, open `Dockerfile` within `.devcontainer` folder. Follow [Dockerfile reference](https://docs.docker.com/engine/reference/builder/#run) to extend the default container we provide. For example, install the *curl* utility in the container:
 
![Dockerfile](https://github.com/microsoft/vscode-iot-workbench/blob/master/docs/images/faq/dockerfile.png)

Then, run VS Code command **Remote-Containers: Rebuild Container** to rebuild the container that includes your change.

### Arduino

#### How can I find more samples for the devices?

You can use VS Code command **Azure IoT Device Workbench: Open Examples** to select the device and open the sample gallery page to view and try samples that we created for the device.

<img src="https://raw.githubusercontent.com/microsoft/vscode-iot-workbench/master/docs/images/open-examples.gif" />

#### How to provision Azure services within VS Code?

You can use VS Code command **Azure IoT Device Workbench: Provision Azure Services** to provision Azure service for your current project.

<img src="https://raw.githubusercontent.com/microsoft/vscode-iot-workbench/master/docs/images/provision.gif" />

> Note: 
> -  When invoking the **Azure IoT Device Workbench: Provision Azure Services...** command with Azure IoT Hub and Azure Functions, by default, Azure Functions use the IoT Hub consumer group of `$Default`. To switch to another consumer group, please follow the [guide](https://docs.microsoft.com/azure/iot-hub/iot-hub-create-through-portal) to create a new consumer group in Azure Portal. Then in the IoT project, modify the following setting in **function.json**:
    ```
    "consumerGroup": "[consumer_group_name]"
    ```
> -  You can open an existing IoT project after you close it. To do so:
    -  In the menu of **Visual Studio Code**, choose *File -> Open Workspace...* .
    -  In file selection panel, navigate to the folder that contains your project and select *{PROJECT_NAME}.code-project*.
    -  Click **Open**.