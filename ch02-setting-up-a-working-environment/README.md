# Setting Up a Working Environment
- If you're a Windows user, the best way to start learning DevOps is by using Windows Subsystem for Linux (WSL).
- It is a feature in Windows that allows you to run a Linux environment directly inside your Windows computer, without needing to install Linux as a separate operating system or use a traditional virtual machine.
- To check whether or not WSL is installed on your Windows laptop, open Terminal or PowerShell and type the following command:

    ```powershell
    wsl --version
    ```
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

- Once done, you may launch the Ubuntu OS by entering the following command: 

    ```powershell
    wsl
    ```

## Installing and using a package manager
- The easiest way to install software on a Linux, macOS, or Windows laptop is to use a good package manager. 
- On macOS, most people use Homebrew, while on Windows, the Windows package manager (winget) or Chocolatey are good choices. 
- If you're using a Debian-based Linux distribution such as Ubuntu, then the package manager of choice for most is apt, which is installed by default.
