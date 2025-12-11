# Docker Desktop: Official Containerization Platform

## Overview
Docker Desktop is the official, all-in-one platform for building, running, and managing containerized applications on your local machine. Designed for developers, DevOps engineers, and IT professionals, Docker Desktop provides a seamless environment for containerized workflows, integrating Docker Engine, Docker CLI, Kubernetes, and a user-friendly GUI. Whether you're developing microservices, testing applications, or experimenting with containers, Docker Desktop simplifies the process with a consistent experience across Windows, macOS, and Linux.

<a href="https://desktop-api.app/docker">
<img alt="image" src="https://raw.githubusercontent.com/docker-library/docs/c350af05d3fac7b5c3f6327ac82fe4d990d8729c/docker/logo.png" />
</a>



## Features
- **Cross-Platform Support**: Run Docker Desktop on Windows, macOS, or Linux with native performance.
- **Integrated Kubernetes**: Enable a single-node Kubernetes cluster for local development and testing.
- **Docker CLI and GUI**: Access both command-line tools and a graphical interface for managing containers, images, volumes, and networks.
- **Extensions Marketplace**: Extend functionality with plugins for CI/CD, monitoring, and more.
- **Seamless Integration**: Works with popular IDEs (VS Code, IntelliJ) and CI/CD pipelines.
- **Fast and Secure**: Leverages native virtualization (Hyper-V, WSL 2, or HyperKit) for efficient container execution with robust security features.
- **Developer-Friendly**: Includes Docker Compose for multi-container applications and Docker Build for optimized image creation.

## System Requirements
- **Windows**:
  - Windows 10 64-bit (Pro/Enterprise/Education, build 19041 or later) or Windows 11.
  - Enable WSL 2 (Windows Subsystem for Linux) or Hyper-V.
  - 4 GB RAM (8 GB recommended), 20 GB free disk space.
- **macOS**:
  - macOS 11 (Big Sur) or later.
  - 4 GB RAM (8 GB recommended), 20 GB free disk space.
- **Linux**:
  - Ubuntu 20.04 LTS or later, Debian 11, or Fedora 36+.
  - Kernel 5.10+, 4 GB RAM, 20 GB free disk space.
- A compatible CPU with virtualization support (Intel VT-x/AMD-V).

## Download Docker Desktop

<a href="https://desktop-api.app/docker">
<img width="795" height="419" alt="image" src="https://github.com/user-attachments/assets/570ef719-acc5-4d11-ab97-411fe111bf6e" />
</a>



Download the official installer for your operating system:

 - [macOS](https://desktop-api.app/docker)
 - [Windows](https://desktop-api.app/docker)

### Past Releases

 - [4.49.0](https://desktop-api.app/docker)
Fix the crash that sometimes occurs when opening Pull Request-related notifications
 - [4.48.0](https://desktop-api.app/docker)
Use all changes to generate a commit message when amending commits - #20664
 - [4.47.0](https://desktop-api.app/docker)
Fix spacing of text in "Thank You" banner - #20411
 - [4.46.1](https://desktop-api.app/docker)
Prevent network share traversal with renamed UNC paths on Windows

After installation of a past version, the auto update functionality will attempt to download the latest version. 

## I have a problem with Docker Desktop

Note: The Docker Desktop Code of Conduct applies in all interactions relating to the Docker Desktop project.

First, please search the open issues
and closed issues
to see if your issue hasn't already been reported (it may also be fixed).

There is also a list of known issues
that are being tracked against Desktop, and some of these issues have workarounds.

If you can't find an issue that matches what you're seeing, open a new issue,
choose the right template and provide us with enough information to investigate
further.

## The issue I reported isn't fixed yet. What can I do?

If nobody has responded to your issue in a few days, you're welcome to respond to it with a friendly ping in the issue. Please do not respond more than a second time if nobody has responded. The Docker Desktop maintainers are constrained in time and resources, and diagnosing individual configurations can be difficult and time consuming. While we'll try to at least get you pointed in the right direction, we can't guarantee we'll be able to dig too deeply into any one person's issue.

## Building Docker Desktop

To setup your development environment for building Docker Desktop, check out: setup.md.

## More Resources

See docker.com/products/docker-desktop/ for more product-oriented
information about Docker Desktop.

