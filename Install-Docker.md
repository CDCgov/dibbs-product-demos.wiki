# Installing Docker

- <a href="#id-windows">Windows</a>
- <a href="#id-linux">Linux</a>
- <a href="#id-macos">macOS</a>

## Windows <a id="id-windows">

### Official Docker docs

> [!TIP]
> **Official Docker documentation:**
> [Install Docker Desktop on Windows](https://docs.docker.com/desktop/install/windows-install/)

> [!NOTE]
> **Deciding on WSL or not WSL**
> The Windows Subsystem for Linux (WSL) can be a powerful tool that you can enable on your Windows machine. If you're comfortable with the command line and would like to take advantage of it you can learn about how to turn it on [here](https://learn.microsoft.com/en-us/windows/wsl/install). Before embarking on this ensure that you're running a version of Windows that supports it, from the docs: "You must be running Windows 10 version 2004 and higher (Build 19041 and higher) or Windows 11 to use the commands below".

Once you're running WSL you can chose to install Docker using the [Linux](#id-linux) examples.

### `scoop`

There are also package managers that provide easy to use command line tools for installing software on Windows. Particularly a tool called [`scoop`](https://github.com/ScoopInstaller/Scoop).

_Install [`scoop`](https://github.com/ScoopInstaller/Scoop#installation) and then run the following command to use `scoop` to install Docker_:

```powershell
scoop install docker
```

## Linux <a id="id-linux">

### Official Docker docs

> [!TIP]
> **Official Docker documentation:**
> [Install Docker Desktop on Linux](https://docs.docker.com/desktop/install/linux-install/)

Officially there are `.deb` and `.rpm` packages for the following Linux distributions and architectures:

|Platform| `x86_64` / `amd64`|
|------|------|
|[Ubuntu](https://docs.docker.com/desktop/install/ubuntu/)|	✅
|[Debian](https://docs.docker.com/desktop/install/debian/)|	✅
|[Red Hat Enterprise Linux (RHEL)](https://docs.docker.com/desktop/install/rhel/)|	✅
|[Fedora](https://docs.docker.com/desktop/install/fedora/)|	✅

> [!TIP]
> We recommend that you follow the specific documentation for your Linux distribution to ensure that Docker is set up correctly for your system.

## macOS <a id="id-macos">

### Official Docker docs

> [!TIP]
> **Official Docker documentation:**
> [Install Docker Desktop on macOS](https://docs.docker.com/desktop/install/mac-install/)

> [!WARNING]
> Make sure you know what kind of processor you are using on your Mac device. If you have an 'Apple Silicon' or 'M series' chip, you'll need to make sure you follow those instructions. If you are using a Mac with an Intel chip, make sure you follow those specific instructions.

### Using Homebrew

There are also package managers that provide easy to use command line tools for installing software on macOS. Particularly a tool called [Homebrew](https://brew.sh/).

Once you've installed Homebrew you can use the `brew` command to install Docker:

```bash
brew install docker
```
