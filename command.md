# Terminal Command Cheat Sheet

## Navigation & Files
* Go to home directory: `cd`
* List all files (including hidden `.` files): `ls -la`
* Create a folder: `mkdir folder_name`
* `df -h` :disk free and human-readable.
* `find ~ /data -iname "*jug*" 2>/dev/null` :

```
-iname :Means "case-insensitive name", matching filenames regardless of uppercase or lowercase letters, 
"*jug*" :The search pattern, where * acts as a wildcard for any characters before or after "jug",
2>/dev/null :because / includes protected Ubuntu system folders, your screen will fill up with Permission denied lines unless you add 2>/dev/null at the end:.
```

## Python Virtual Environments
* `python3 --version`	Check Python version
* `sudo apt install python3-venv`	Install virtual environment support,(Tip: You can add -y at the end to automatically say "yes" to the installation prompt.)
* `cd /data/python_test`	Enter your project folder
* `python3 -m venv .venv`	Create a virtual environment
* `source .venv/bin/activate`	Activate the environment
* `python -m pip install -r requirements.txt` Install the required Python packages,as requirements.txt
* `python -m pip install --upgrade pip`	Upgrade pip
* Deactivate: `deactivate`
* Install package: `pip install package_name`
* Check your Python interpreter: `which python`
* Run the pip module belonging to this Python interpreter and install Pygame: `python -m pip install pygame`
* Install Ubuntu software packages: `sudo apt install`
* Install Python packages: `pip install`


## Multi-Line Commands (Example)
```
# Use triple backticks with 'bash' for multi-line scripts
cd ~/my_project
source .venv/bin/activate
python3 main.py
```

## NTNU VPN Connectton 
* Check whether F5 VPN is already installed: `which f5fpc`
* Check the downloaded file: `ls -lh | grep -i f5`
* show only .deb files: `ls -lh *.deb`
* Install the package: `sudo apt install ./linux_f5cli.x86_64.deb`
* Connect VPN	:`f5fpc -s -t https://vpn.ntnu.edu.tw/`
* Check VPN status	:`f5fpc -i`
* Disconnect VPN	:`f5fpc -o`
* Check VPN interface	:`ip -br addr`
```
If you see something similar to:tun0    UNKNOWN    140.122.xx.xx
and the F5 status is established, your VPN is successfully connected.
```
* Check network routes	:`ip route`


## VSC Essential Markdown Features (For Cleaner Notes)
```
# Beyond headings, lists, and code blocks, these basic tools from the Markdown Guide Cheat Sheet help highlight warnings and separate sections:
• Bold and Italic. Wrap text in double asterisks for **bold** (key terms) or single asterisks for *italic* (notes or side comments).
• Blockquotes. Start a line with >  to create a highlighted callout box for important warnings or tips.
• Horizontal Rules. Type --- on an empty line to draw a clean divider between major sections.
• Links. Use [Link Text](https://example.com) to save helpful documentation URLs directly inside your notes.
• Task Lists. Use - [ ]  and - [x]
``` 

## Ubuntu :
* `Super(windows) + D` hides (minimizes) all open windows to show your desktop.
* `Ctrl + D` is an active shortcut (most commonly used to exit the terminal).
* `Ctrl + X`（^X Exit）
* `Ctrl + O`（^O Write Out）
* `sudo snap set system refresh.retain=2` 
  ``` 
  This command limits how many old versions of Snap apps Ubuntu keeps on your disk.Sets the retention limit to 2 versions (your current active    
  version plus 1 backup). By default, Ubuntu keeps 3 or more old revisions of every Snap app, which creates extra virtual disk mounts
  ```
* `systemd-analyze --user blame | head -n 15` This command lists the 15 slowest background services that launched after you 
   logged into your desktop.
* `time bash -i -c exit` This command measures exactly how fast your terminal shell starts up and loads your personal settings (~/.bashrc).
* `systemd-analyze --user blame | head -n 15` This command lists the 15 slowest background services that launched after you logged into your desktop.


## Install SSD testing tools
* `sudo apt update`
* `sudo apt install hdparm fio smartmontools nvme-cli` 
```
• hdparm: Quick, single-threaded read-speed testing and drive parameter inspection (great for a fast baseline check, though limited on NVMe drives).
• fio (Flexible I/O Tester): The industry-standard storage benchmarking tool. Unlike hdparm or dd, fio tests multi-queue, random, and sequential read/write speeds (IOPS and throughput) to show your NVMe SSD's true maximum performance.
• smartmontools: Provides smartctl, which reads SMART (Self-Monitoring, Analysis, and Reporting Technology) health data across all drive types (SATA SSDs, traditional spinning HDDs, and NVMe drives) to predict hardware failure.
• nvme-cli: The specialized NVMe management suite (nvme), giving you deeper NVMe-specific health logs, firmware tools, and controller details than smartctl alone.
```
## Check SSD information:
* `lsblk`	Identify SSD
* `lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS,MODEL` This will show your SSDs, partitions, and mount points.
* `df -h`	Check storage capacity
* `df -h / /data` hecks and displays the available and used disk space specifically for your root filesystem (/) and   
                  your /data directory in a human-readable format.
* `du -sh /data/*` 	Check individual folder sizes
* `sudo nvme list`	Identify NVMe SSD
* `sudo nvme smart-log /dev/nvme0n1`	Check SSD health
* `which nvme`	Check executable location

## Check audio devices:
* `wpctl status`	Check PipeWire audio devices and the current default audio output.
* `aplay -l`	List available hardware audio playback devices.
* `pactl list short sinks`	List available audio outputs, including HDMI speakers.
* `speaker-test -c 2 -t wav`	Test left and right speakers using voice audio. Press *Ctrl + C to stop.
* `gnome-control-center sound`	Open Ubuntu sound settings.
* `nvidia-smi`	Check NVIDIA GPU information and driver status.
```
Command arguments:
- -l: List playback hardware devices.
- -c 2: Use two audio channels (left and right).
- -t wav: Use WAV audio for speaker testing.
- sinks: Audio output devices.
```

## Install Mandarin Chinese Keyboard on Ubuntu 24.04:
* `sudo apt update`
* `sudo apt install fcitx5 fcitx5-chewing fcitx5-config-qt`
```
fcitx5:	Input method framework
fcitx5-chewing:	Traditional Chinese Zhuyin input method
fcitx5-config-qt:	Graphical input method configuration tool

Command	Function
fcitx5:	Start Fcitx5
fcitx5 -r:	Restart Fcitx5
fcitx5-configtool:	Open input method settings
fcitx5-diagnose:	Diagnose input method problems
fcitx5-remote:	Check input method status
fcitx5-remote -t:	Toggle input method
```
* `im-config -n fcitx5`:	Set Fcitx5 as the default
* `echo $XDG_SESSION_TYPE`:	Check X11 or Wayland
* `fcitx5-configtool` Configure the Chinese keyboard


## Virtual Machine (VM) :

* `gnome-boxes` :This opens GNOME Boxes.
* `which gnome-boxes` :check whether GNOME Boxes is installed.
* `nautilus /data/VM_shared/` : Previously, you configured a shared folder at:/data/VM_shared/,To open it in  
   Ubuntu.
* `virsh -c qemu:///session list --all` : Virtual Shell, --connect, Check your virtual machine's status.


## GitHub install:

* `sudo apt update` :refreshes your local list of available software packages.
* `sudo apt install git -y` :automatically download and install Git with administrator privileges without
   asking for confirmation.
* `git --version` :checks if Git is installed and displays its version number.   

* `cd ~/Desktop/Projects` : change directory.
* `git clone https://github.com` : To download a GitHub repository.
* `git clone https://github.com ~/Desktop/NewFolderName`: downloads a project from GitHub and simultaneously chooses both the location where it gets saved and the new name for the folder.


## Before editing Git commands to memorize:
* Before editing
* `git status`
* `git pull --ff-only`
* `git status`
* Start working	> Edit files in VS Code
* After editing	`git status`
* Stage changes	`git add .`
* Save changes locally	`git commit -m "XXX Update notes"` 
* Upload to GitHub	`git push`
* `git log --oneline`:	View commit history
* `git remote -v`:Check the connected repository


## Git : forgot to pull before editing

Phase 1: Get the Latest Updates (Before Editing)
* 1. `cd /data/notes` — Go to your notes folder.
* 2. `git status` — Check if you left any unsaved edits behind.
* 3. `git stash` -u (Skip if git status says clean) — Hide any unsaved edits in the drawer.
* 4. `git pull`--ff-only — Safely download the latest updates from GitHub.
* 5. `git stash pop` (Skip if you didn't stash) — Put your edits back onto your desk.

Phase 2: Do Your Work

• Open your files, write, and edit your notes as usual.

Phase 3: Save & Upload Your Work (After Editing)
* 6. `git status` — Review which files you modified or added.
* 7. `git add` . — Select all your changes to be saved.
* 8. `git commit` -m "update notes" — Take a permanent snapshot with a short message.
* 9. `git push` — Upload your snapshot to GitHub


## blender install
* blender-4.5.9-linux-x64.tar.xz :downloaded filename
* `cd ~/Downloads`
* `ls -lh | grep -i blender` :Check the filename
* `tar -xf blender-4.5.9-linux-x64.tar.xz` :Extract Blender
```
• tar: The standard Linux command-line utility for archiving and extracting files.
• -x: Extract files from an archive.
• -f: File, specifying that the next argument is the target archive filename (modern versions of tar automatically detect .xz compression, so you don't need to explicitly add the -J flag).
```
* `cd blender-4.5.9-linux-x64` :Navigate into the extracted folder
* `./blender` : launch blender directly


## latex: Useful keyboard shortcuts
* Ctrl + S	:Save document
* Ctrl + Alt + B	:Compile LaTeX
* Ctrl + Alt + V	:Preview PDF
* Ctrl + Shift + G	:Open Git Source Control
* Ctrl + Shift + P	:Open Command Palette
* texcount -sub=section main.tex: calculate the total amount of words

## Mujoco 
* `python -m mujoco.viewer --mjcf=main_vertical.xml` : open the xml file. 



## Reference management	Zotero:
*
*
*