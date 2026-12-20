# Setting Up a Working Environment
- Please note that the scope is limited to the Windows users.
- For a Windows user, the best way to start learning DevOps is by using **Windows Subsystem for Linux (WSL)**.
- WSL is a feature in Windows that allows you to run a Linux environment directly inside your Windows computer, without needing to install Linux as a separate operating system or use a traditional virtual machine.
- To check whether or not WSL is installed on your Windows laptop, open Terminal or PowerShell and type the following command:

    ```powershell
    wsl --version
    ```
- If WSL is not installed, based on the error shown by the output, search from the Internet on how to fix the installation.
- If WSL is installed, now check on the installed Linux OS, as per command below:

    ```powershell
    wsl --list --verbose
    ```
    
    or
    
    ```powershell
    wsl -l -v
    ```

- If there is no installed Linux OS, you may install the default Ubuntu Linux OS on WSL by entering the following command:

    ```powershell
    wsl --install
    ```

- Once installation is done, you may finf and launch Ubuntu OS from Windows start menu or simply by entering the following command: 

    ```powershell
    wsl
    ```

## Installing and Using a Package Manager
- The easiest way to install software on a Linux, macOS, or Windows laptop is to use a good package manager. 
- On macOS, most people use Homebrew, while on Windows, the Windows package manager (winget) or Chocolatey are good choices.
- Since we are going to use WSL Ubuntu, the package managers of macOS and Windows are not discussed here. 
- A Debian-based Linux distribution such as Ubuntu has the package manager **apt**, which is widely used and installed by default.

## Installing Git
- From your WSL Ubuntu, execute the following command:

    ```bash
    sudo apt update && sudo apt install -y git
    ```

- Once Git is installed, verify that it is working.

    ```bash
    git --version
    ```

## Installing VS Code
- Since we are going to use WSL Ubuntu, we may install VS Code by downloading and running the respective installer from https://code.visualstudio.com/docs/setup/windows.
- Once installed, open VS Code, click the Extensions icon on the left sidebar, search for WSL, and install Microsoft's WSL extension.
- Please note that the VS Code installation target is on Windows's local disk, not on WSL Ubuntu.
- So, without WSL extension, VS Code is unable to communicate with WSL Ubuntu.
- To verify whether or not VS Code is connected to WSL Ubuntu, look at the bottom-left conner of VS Code interface.
- It should indicate *WSL: Ubuntu* but if not, click on it and then select *Connect to WSL*.

## Installing Docker Desktop
- Like VS Code installation, we may install Docker Desktop by downloading and running the installer from https://www.docker.com/get-started/.
- Once installed, we need to enable WSL integration from Docker Desktop's settings.
- After that, restart Docker Desktop and execute the following command from WSL Ubuntu:

    ```bash
    docker version
    ```

- We can see that from the output, it consists of two parts – a client and a server.
- To see whether you can run containers, enter the following command:

    ```bash
    docker container run hello-world
    ```
    
- By referring to the output, you will have noticed that Docker didn't find an image called *hello
world:latest* locally, and thus decided to download it from a Docker image registry. 
- Once downloaded, Docker Engine created a container from the image and ran it. 
- The application runs inside the container and then outputs all the text, starting with *Hello from Docker!*
- This is proof that Docker is installed and working correctly on your machine.
- Let us try another funny test image that is usually used to check the Docker installation.

    ```bash
    docker container run rancher/cowsay <any-text>
    ```

- Now, open Docker Desktop, click on **Containers** tab, and see the list of containers found in the Docker system.
- If you realize, these are the containers that were previously created from the *hello-world* and *rancher/cowsay* Docker images.