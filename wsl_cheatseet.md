
# 🚀 **WSL Complete Cheatsheet**
> 🧠 *For developers, engineers, and power users mastering Windows Subsystem for Linux (WSL).*

---

## ⚙️ **Basic WSL Management Commands**
| 🧩 Command | 💬 Description |
|------------|----------------|
| `wsl` | 🐧 Launches your default Linux distribution. |
| `wsl -l` or `wsl --list` | Lists installed distributions. |
| `wsl -l -v` | 📜 Lists installed distros with version and state. |
| `wsl -d <DistroName>` | Runs a specific distribution. |
| `wsl --setdefault <DistroName>` | Sets the default distribution. |
| `wsl --set-version <DistroName> <Version>` | Converts a distro between WSL 1 and WSL 2. |
| `wsl --install -d ubuntu-22.04` | 🧰 Installs a specific distribution. |
| `wsl --set-default-version <Version>` | Sets the default version (1 or 2) for new installs. |
| `wsl --set-version Ubuntu-22.04 2` | 🔁 Converts between WSL 1 ↔ WSL 2. |
| `wsl --terminate <DistroName>` | Stops a running distribution. |
| `wsl --shutdown` | 🧯 Shuts down all running WSL instances. |
| `wsl --unregister <DistroName>` | ❌ Deletes the distro and its data. |
| `wsl --install` | Installs WSL with default Ubuntu distro. |
| `wsl --install -d <DistroName>` | Installs a specific Linux distribution. |
| `wsl --update` | 🔄 Updates WSL kernel and components. |
| `wsl --status` | 📋 Displays WSL configuration and kernel info. |
| `wsl --help` | Displays help information. |


> 💡 **Tip:** Use `wsl --help` for all options and `wsl --status` to check system details.

---

## 🧰 **File System & Integration**
```bash
explorer.exe .        # Open current folder in Windows Explorer
code .                # Open folder in VS Code (requires Remote WSL)
notepad.exe file.txt  # Edit Linux files in Notepad
wslpath /path/to      # Converts between Windows and Linux paths
wslpath -w /path/to   # Convert Linux path → Windows path
wslpath -u /path/to   # Convert Windows path → Linux path
wslpath -m /path/to   # Converts to Windows format using `/` slashes
```
> 🪟 *WSL lets Windows and Linux share files seamlessly!*

---

## 🔧 **Networking & System Commands**
| Command | Description |
|----------|--------------|
| `ip addr` | 🌐 Show network interfaces inside Linux. |
| `ping google.com` | 📶 Test internet connectivity. |
| `wsl --export <DistroName> <File.tar>` | 💾 Backup a distro. |
| `wsl --import <DistroName> <Location> <File.tar>` | ♻️ Restore a distro. |
| `wsl --mount <Disk>` | 💽 Mount physical disks. |
| `wsl --unmount <Disk>` | 🧱 Unmount a disk. |
| `wsl --mount --bare` | Lists available disks without mounting. |
| `wsl --version` | 🧮 Show WSL engine version. |

---

## 💻 **Run Linux Commands from Windows**
```bash
wsl ls -la          # List files
wsl uname -a        # Kernel and OS info
wsl grep "main" file.txt  # Run grep directly
```


---

## Useful Commands Inside Linux

| Command | Description |
|----------|--------------|
| `sudo apt update && sudo apt upgrade` | Updates system packages. |
| `lsb_release -a` | Displays Linux distribution info. |
| `uname -a` | Shows kernel information. |
| `df -h` | Displays disk usage. |
| `free -h` | Displays memory usage. |
| `exit` | Exits WSL back to Windows. |

---

## Developer and Advanced Options

| Command | Description |
|----------|--------------|
| `wsl --exec <Command>` or `wsl -e <Command>` | Executes a Linux command without launching a shell. |
| `wsl --cd <path>` | Starts WSL in a specific directory. |
| `wsl --kernel <path>` | Specifies a custom Linux kernel. |
| `wsl --no-launch` | Installs a distro but does not launch it. |
| `wsl --import-in-place <DistroName> <VHDFile>` | Registers an existing VHD as a distro. |
| `wsl --unmount --all` | Unmounts all disks. |

---

## Cleanup and Maintenance

| Command | Description |
|----------|--------------|
| `wsl --shutdown` | Shuts down all running WSL instances. |
| `wsl --unregister <DistroName>` | Deletes the specified distro and its data. |
| `wsl --unmount --all` | Unmounts all disks from WSL. |
| `wsl --update rollback` | Rolls back to the previous kernel version. |

---

> 🧩 Combine the best of both worlds — Linux tools from PowerShell!

---

## 🧩 **Essential Linux Tools (CLI)**
| 🧠 App | ⚙️ Install | ▶️ Run |
|--------|-------------|---------|
| **curl** | `sudo apt install curl -y` | `curl https://example.com` |
| **git** | `sudo apt install git -y` | `git --version` |
| **vim / nano** | `sudo apt install vim nano -y` | `vim` / `nano` |
| **htop** | `sudo apt install htop -y` | `htop` |
| **neofetch** | `sudo apt install neofetch -y` | `neofetch` |
| **tree** | `sudo apt install tree -y` | `tree` |
| **python3 / pip3** | `sudo apt install python3 python3-pip -y` | `python3` |
| **nodejs / npm** | `sudo apt install nodejs npm -y` | `node` |
| **docker** | `sudo apt install docker.io -y` | `sudo service docker start` |
| **zsh + oh-my-zsh** | `sudo apt install zsh -y` → then install oh-my-zsh | `zsh` |
| **fzf** | `sudo apt install fzf -y` | `fzf` |
| **bat** | `sudo apt install bat -y` | `bat file.txt` |
| **glow** | `sudo apt install glow -y` | `glow cheatsheat.md` |
| **pandoc** | `sudo apt install pandoc -y` | `pandoc file.md -o file.pdf` |
| **nmap** | `sudo apt install nmap -y` | `nmap localhost` |

---

### 💡 **Install All at Once**
```bash
sudo apt update && sudo apt install -y curl wget git vim htop neofetch tree tmux python3 python3-pip nodejs npm build-essential cmake docker.io zsh glow bat exa fzf pandoc jq nmap ufw
```

✅ *One-liner setup for a full developer workstation!*

---

## 🪟 **GUI (Desktop) Apps for WSL**
| 🖥️ App | ✨ Purpose | ⚙️ Install | ▶️ Run |
|---------|------------|-------------|---------|
| 🦊 **Firefox** | Web browser | `sudo apt install firefox -y` | `firefox &` |
| 🖋️ **Gedit** | Simple text editor | `sudo apt install gedit -y` | `gedit &` |
| 🧩 **VS Code** | GUI IDE | `sudo apt install code -y` | `code &` |
| 🎨 **GIMP** | Image editor | `sudo apt install gimp -y` | `gimp &` |
| 🧾 **LibreOffice** | Office suite | `sudo apt install libreoffice -y` | `libreoffice &` |
| 🎬 **VLC** | Media player | `sudo apt install vlc -y` | `vlc &` |
| 🧮 **Inkscape** | Vector graphics | `sudo apt install inkscape -y` | `inkscape &` |
| 🪄 **Krita** | Digital painting | `sudo apt install krita -y` | `krita &` |
| 🎧 **Audacity** | Audio editing | `sudo apt install audacity -y` | `audacity &` |
| 🎥 **OBS Studio** | Screen recorder | `sudo apt install obs-studio -y` | `obs &` |
| 🗂️ **FileZilla** | FTP client | `sudo apt install filezilla -y` | `filezilla &` |
| 🪟 **Gnome Disks** | Disk manager | `sudo apt install gnome-disk-utility -y` | `gnome-disks &` |

> 💡 *GUI apps work natively in WSLg (Windows 11). For older Windows 10, use an X server like VcXsrv.*

---

## 🧠 **Quick System Info**
```bash
neofetch        # Show system summary
htop            # Monitor CPU and memory
df -h           # Disk usage
free -h         # Memory usage
```
> 🧾 *These tools help monitor WSL performance in real time.*

---

## 🧹 **Cleanup & Maintenance**
```bash
wsl --shutdown                 # Stop all WSL instances
wsl --unregister Ubuntu-22.04  # Delete distro
sudo apt autoremove -y         # Clean unused packages
sudo apt clean                 # Clear cached files
```

---

> 🪄 **Remember:**  
> - 🐧 **WSL 1** → Lightweight, fast file access  
> - 🧱 **WSL 2** → Real kernel, Docker support, GPU access  
> - 🚀 You can run **AI/ML**, **Docker**, **ROS2**, and **GUI** apps!

---

### ✍️ **Created by Ali Mahdi**  
📅 November 2025  
🔗 For personal + professional WSL mastery.  
🌈 *Stay curious. Automate everything.*
