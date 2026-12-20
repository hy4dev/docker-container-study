# Setting Up a Working Environment
- If you are a Windows user, the best way to start learning DevOps is by using Windows Subsystem for Linux (WSL).
- WSL is a feature in Windows that allows you to run a Linux environment directly inside your Windows computer, without needing to install Linux as a separate operating system or use a traditional virtual machine.
- To check whether or not WSL is installed on your Windows laptop, open Terminal or PowerShell and type the following command:

    ```powershell
    wsl --version
    ```
- If WSL is not installed on your laptop, please check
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
- Since, we are going to use WSL Ubuntu, the package managers of macOS and Windows are not discussed here. 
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
- Since we are going to use WSL Ubuntu, we may install VS Code by downloading the respective installer from https://code.visualstudio.com/docs/setup/windows and execute the installer.
- Please note that the installation is on local disk, not on WSL Ubuntu, but the installed VS Code is still able to connect to WSL Ubuntu.
- Alternatively, we may install VS Code on WSL Ubuntu by using Snap.
- Most Debian and Ubuntu systems come with Snap pre-installed and you may verify it by executing command below:

    ```bash
    snap --version
    ```

- If Snap is not installed, you will need to install it.

    ```bash
    sudo apt update
    sudo apt install snapd
    ```

- Now, to install VS Code via Snap, execute the following:

    ```bash
    sudo snap install --classic code
    ```

- Once VS Code has been installed successfully (via Snap or installer), verify the installation:

    ```bash
    code --version
    ```