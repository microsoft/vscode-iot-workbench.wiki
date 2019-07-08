# Azure IoT Device Workbench FAQ

## Table of Contents

### Embedded Linux <sup>preview</sup>

* [When creating a new project, why I get warning "The project is open in Docker container now..."](#when-creating-a-new-project-why-i-get-warning-the-project-is-open-in-docker-container-now)?


## FAQ

### Embedded Linux <sup>preview</sup>

#### When creating a new project, why I get warning "The project is open in Docker container now..."?

If you are already in a project window opened and run command "Azure IoT Device Workbench: Create Project..." from this window. You will get the warning message "The project is open in a Docker container now, open a new window and run this command again."

![Create new project warning](./docs/images/faq/create-new-project-warning.png)

When you see the left bottom status bar with "Dev Container:", it means everything is running in a container instead of your local machine. Currently it is a restriction of the VS Code Remote that you can not spin up a new dev container directly from one existing container. That's why you have to do it manually.