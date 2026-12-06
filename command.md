# Terminal Command Cheat Sheet

## Navigation & Files
* Go to home directory: `cd`
* List all files (including hidden `.` files): `ls -la`
* Create a folder: `mkdir folder_name`
* `df -h` :disk free and human-readable.
* `find ~ /data -iname "*jug*" 2>/dev/null` :

```bash
-iname :Means "case-insensitive name", matching filenames regardless of uppercase or lowercase letters, 
"*jug*" :The search pattern, where * acts as a wildcard for any characters before or after "jug",
2>/dev/null :because / includes protected Ubuntu system folders, your screen will fill up with Permission denied lines unless you add 2>/dev/null at the end:.
```
* `lsblk` :to list connected storage drives.
*

## Python Virtual Environments
* Create `.venv`: `python3 -m venv .venv`
* Activate: `source .venv/bin/activate`
* Deactivate: `deactivate`
* Install package: `pip install package_name`
* Check your Python interpreter: `which python`
* Run the pip module belonging to this Python interpreter and install Pygame: `python -m pip install pygame`
* Install Ubuntu software packages: `sudo apt install`
* Install Python packages: `pip install`


## Multi-Line Commands (Example)
```bash
# Use triple backticks with 'bash' for multi-line scripts
cd ~/my_project
source .venv/bin/activate
python3 main.py
```

## NTNU VPN Connectton 
* Action	Command
* Connect VPN	:`f5fpc --start --host https://vpn.ntnu.edu.tw/`
* Check VPN status	:`f5fpc --info`
* Disconnect VPN	:`f5fpc --stop`
* Check VPN interface	:`ip -br addr`
* Check network routes	:`ip route`


## VSC Essential Markdown Features (For Cleaner Notes)

```bash
# Beyond headings, lists, and code blocks, these basic tools from the Markdown Guide Cheat Sheet help highlight warnings and separate sections:
• Bold and Italic. Wrap text in double asterisks for **bold** (key terms) or single asterisks for *italic* (notes or side comments).
• Blockquotes. Start a line with >  to create a highlighted callout box for important warnings or tips.
• Horizontal Rules. Type --- on an empty line to draw a clean divider between major sections.
• Links. Use [Link Text](https://example.com) to save helpful documentation URLs directly inside your notes.
• Task Lists. Use - [ ]  and - [x]
``` 

## Ubuntu Hotkey :
* `Super(windows) + D` hides (minimizes) all open windows to show your desktop.
* `Ctrl + D` is an active shortcut (most commonly used to exit the terminal).
* `Ctrl + L` Enter a folder path


## Vsc Hotkey :
* `Ctrl + Shift +V` : preview


## Virtual Machine (VM) :

* `gnome-boxes` :This opens GNOME Boxes.
* `which gnome-boxes` :check whether GNOME Boxes is installed.
* `nautilus /data/VM_shared/` : Previously, you configured a shared folder at:/data/VM_shared/,To open it in  
   Ubuntu.
* `virsh -c qemu:///session list --all` : Virtual Shell, --connect, Check your virtual machine's status.


## GitHub :

* `sudo apt update` :refreshes your local list of available software packages.
* `sudo apt install git -y` :automatically download and install Git with administrator privileges without
   asking for confirmation.
* `git --version` :checks if Git is installed and displays its version number.   
* `cd ~/Desktop/Projects` : change directory.
* `git clone https://github.com` : To download a GitHub repository.
* `git clone https://github.com ~/Desktop/NewFolderName` :You can also use this to rename the downloaded folder 
   at the same time.