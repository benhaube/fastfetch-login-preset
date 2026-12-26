<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".assets/icons/square-terminal-dark.png">
    <source media="(prefers-color-scheme: light)" srcset=".assets/icons/square-terminal-light.png">
    <img alt="Project logo" src=".assets/icons/square-terminal-light.png" width="250" height="250">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/benhaube/fastfetch-login-preset/blob/master/LICENSE"><img alt="GitHub License" src="https://img.shields.io/github/license/benhaube/fastfetch-login-preset?label=License" style="vertical-align: middle"></a>
  &nbsp;
  <a href="https://github.com/benhaube/fastfetch-login-preset"><img alt="GitHub Repo stars" src="https://img.shields.io/github/stars/benhaube/fastfetch-login-preset?style=flat&label=Repo%20Stars" style="vertical-align: middle"></a>
  &nbsp;
  <a href="https://github.com/benhaube/fastfetch-login-preset"><img alt="GitHub Downloads (all assets, all releases)" src="https://img.shields.io/github/downloads/benhaube/fastfetch-login-preset/total?label=Downloads" style="vertical-align: middle"></a>
  &nbsp;
  <a href="https://github.com/benhaube/fastfetch-login-preset/releases/latest"><img alt="GitHub Tag" src="https://img.shields.io/github/v/tag/benhaube/fastfetch-login-preset?label=Release" style="vertical-align: middle"></a>
</p>

<p align="center">
  <a href="#install">Install Presets</a>
  ·
  <a href="#zimaos">ZimaOS Setup</a>
  ·
  <a href="#screenshots">Screenshots</a>
</p>

<p>
  <h1 align="center">
    Fastfetch Login Preset
  </h1>
</p>

This is a preset for Fastfetch that is intended to run on login when you open a terminal, or login to your server over SSH. It shows relevant system information and an ASCII logo of your operating system. You can change the colors of the presets to match your distribution. Currently, they are cyan to match fedora. 

This preset requires a [Nerd Font](https://www.nerdfonts.com/) to be installed and set in your terminal to properly display the icons. If you are using a mobile device (such as a laptop) you can use the `login-mobile.jsonc` preset instead to show power adaptor and battery information. If your computer does not have an active Wi-Fi connection you can use the `login-no-wifi.jsonc` preset.

## Install

1. Install `fastfetch` if you have not already:

    + Fedora/RHEL based distributions:

        ```Bash
        sudo dnf install fastfetch
        ```
    + Debian/Ubuntu based distributions:

        ```Bash
        sudo apt install fastfetch
        ```
    + Visit the `fastfetch` [Github](https://github.com/fastfetch-cli/fastfetch.git) repository if it is not available in your distribution's package manager, or to install a newer version. 

2. Download the desired preset from the latest release: [Releases](https://github.com/benhaube/fastfetch-login-preset/releases/latest)
3. Unpack the tarball with your file manager or with the following command:

    ``` bash
    tar -xvf login*.tar.gz
    ```

4. Copy the preset file into the `/usr/share/fastfetch/presets` directory:

    ``` bash
    # Replace 'login.jsonc' with the actual file name for your preset
    sudo cp login.jsonc /usr/share/fastfetch/presets/login.jsonc
    ```

5. Backup your original `.bashrc` file in case you make a mistake:

    ```Bash
    cp .bashrc .bashrc.bkp
    ```

6. Go back to your `/home/user/` directory and edit the `.bashrc` file to add the `fastfetch` command:

    ```Bash
    cd ~
    nano .bashrc
    ```
7. Add the following to the end of your `.bashrc` file:

    ```Bash
    # Run the fastfetch command with the login.jsonc profile at login
    echo "" && fastfetch -c login
    ```
8. <kbd>⌃ Ctrl</kbd> + <kbd>O</kbd> then <kbd>↵ Enter</kbd> to save the changes and <kbd>⌃ Ctrl</kbd> + <kbd>X</kbd> to close the file

Now you should be able to open a new terminal window or tab and see the `fastfetch` command run with the `login.jsonc` profile before you get your terminal prompt. 

## ZimaOS

### Install Fastfetch with Script

The install script _(`fastfetch-install.sh`)_ checks with the GitHub API to find the version number for the latest version of Fastfetch, then compares it to the currently installed version _(if necessary)_. If no update is available, then it stops and prints a message saying Fastfetch is already up to date. If there is a new version available, the script will check the system architecture _(`amd64` or `aarch64`)_ create a temporary directory, download the latest tarball, unpack it, and copy the contents into the specified directory. 

```
Usage: fastfetch-install.sh [OPTIONS]

Options:
  -d, --dir <path>  Specify installation directory (default: /opt)
  -v, --version     Show the script version and exit
  -h, --help        Show this help message and exit
```

1. Log into your ZimaOS server via SSH as the `admin` user, enter the `/tmp` directory, and download the `fastfetch-install.sh` shell script.

    ``` bash
    cd /tmp
    curl -fsSLO https://github.com/benhaube/fastfetch-login-preset/releases/latest/download/fastfetch-install.sh
    chmod +x fastfetch-install.sh
    ``` 

2. Run the `fastfetch-install.sh` shell script to install fastfetch.

    ``` bash
    # Install to default directory, '/opt'
    sudo ./fastfetch-install.sh

    # Install to the '/usr' directory
    sudo ./fastfetch-install.sh --bin /usr

    # Install to the '/usr/local' directory
    sudo ./fastfetch-install.sh --bin /usr/local
    ``` 

> [!tip]
> As a bonus, you can move the script into a more permanent location and use the [Cron module](https://github.com/chicohaager/cron) developed by [@chicohaager](https://github.com/chicohaager) to automate the script. This will keep the Fastfetch binary on your server updated with the latest version. If you are not sure where to keep your scripts, I prefer to keep mine in their own directory, `/opt/scripts`.

### Add Login Preset

1. Download the latest version of the ZimaOS preset:

    ``` bash
    cd /tmp
    curl -fsSLO https://github.com/benhaube/fastfetch-login-preset/releases/latest/download/login-zimaos.tar.gz
    ```

2. Extract the contents of the tarball:

    ``` bash
    tar -xvf login-zimaos.tar.gz
    ``` 

3. Move the preset files into the presets directory:

    ``` bash
    cd login-zimaos/
    sudo cp login-zimaos.jsonc /opt/share/fastfetch/presets/login.jsonc
    sudo cp login-zimaos-large.jsonc /opt/share/fastfetch/presets/login-large.jsonc
    ```

    ***Note:*** *The commands rename the preset files to `login.jsonc` and `login-large.jsonc` for simplicity.*

4. Make the logos directory and move the .txt files into it:

    ``` bash
    sudo mkdir /opt/share/fastfetch/logos
    sudo cp zimaos.txt /opt/share/fastfetch/logos
    sudo cp zimaos-large.txt /opt/share/fastfetch/logos
    ```

5. See steps 5 - 8 [above](#install) for instructions on adding the command to the `~/.bashrc` file.

Congratulations! Now you will see a custom Fastfetch preset showing relevant system information every time you log into your ZimaOS server. 

> [!note]
> If you installed Fastfetch into the `/usr` or `/usr/local` directory with the install script, replace `/opt` with the appropriate location while keeping the rest of the path the same. _(e.g., `/usr/local/share/fastfetch/presets`)_ Also, make sure to change the path to the logo in the preset file.
> 
> To run fastfetch with the preset use the command `fastfetch -c login` or `fastfetch -c login-large`.

## Screenshots

<table>
  <tr>
    <td align="center" width="50%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset=".assets/screenshots/fastfetch-login-dark.png">
        <source media="(prefers-color-scheme: light)" srcset=".assets/screenshots/fastfetch-login-light.png">
        <img alt="Screenshot of Fastfetch login preset" src=".assets/screenshots/fastfetch-login-light.png" width="100%">
      </picture><br />
      <sub>Preset: <code>login.jsonc</code></sub>
    </td>
    <td align="center" width="50%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset=".assets/screenshots/fastfetch-login-mobile-dark.png">
        <source media="(prefers-color-scheme: light)" srcset=".assets/screenshots/fastfetch-login-mobile-light.png">
        <img alt="Screenshot of Fastfetch login mobile preset" src=".assets/screenshots/fastfetch-login-mobile-light.png" width="100%">
      </picture><br />
      <sub>Preset: <code>login-mobile.jsonc</code></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset=".assets/screenshots/fastfetch-login-zimaos-dark.png">
        <source media="(prefers-color-scheme: light)" srcset=".assets/screenshots/fastfetch-login-zimaos-light.png">
        <img alt="Screenshot of Fastfetch login ZimaOS preset" src=".assets/screenshots/fastfetch-login-zimaos-light.png" width="100%">
      </picture><br />
      <sub>Preset: <code>login-zimaos.jsonc</code><sub>
    </td>
    <td align="center" width="50%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset=".assets/screenshots/fastfetch-login-zimaos-large-dark.png">
        <source media="(prefers-color-scheme: light)" srcset=".assets/screenshots/fastfetch-login-zimaos-large-light.png">
        <img alt="Screenshot of Fastfetch login ZimaOS preset" src=".assets/screenshots/fastfetch-login-zimaos-large-light.png" width="100%">
      </picture><br />
      <sub>Preset: <code>login-zimaos-large.jsonc</code><sub>
    </td>
  </tr>
</table>
