# Cockpit Navigator
A Featureful File System Browser for Cockpit - remotely browse, manage, edit, upload, and download files on your server through your web browser.  

## Features
With no command line use needed, you can:
* Navigate the entire filesystem,
* Create, delete, and rename files,
* Edit file contents,
* Edit file ownership and permissions,
* Create symbolic links to files and directories,
* Reorganize files through cut, copy, and paste,
* **Upload files by dragging and dropping**,
* **Download files and directories**.

| Browsing Filesystem |
|---------------------|
| ![User Interface](doc/ui_root.png) |

| Editing Content | Editing Properties | 
|-----------------|--------------------|
| ![Edit Contents](doc/ui_editor.png) | ![Edit Preferences](doc/ui_prefs.png) |

# Installation
## Ubuntu 20.04, Ubuntu 22.04
### From 45Drives Repo (Recommended)
```bash
curl -sSL https://repo.45drives.com/setup | sudo bash
sudo apt update
sudo apt install cockpit-file-sharing
```
### Direct from .deb
Installing this way may work for other versions of Ubuntu and Debian, but it is unsupported. You won't get automatic updates this way.
```bash
curl -LO https://github.com/45Drives/cockpit-navigator/releases/download/v0.5.15/cockpit-navigator_0.5.15-1jammy_all.deb
sudo apt install ./cockpit-navigator_0.5.15-1jammy_all.deb
```
## Rocky 8, Rocky 9
### From 45Drives Repo (Recommended)
```bash
curl -sSL https://repo.45drives.com/setup | sudo bash
sudo dnf install cockpit-file-sharing
```
### Direct from .rpm
Installing this way may work for other versions of Rocky/Centos/RHEL/Fedora/etc, but it is unsupported. You won't get automatic updates this way.
```bash
# dnf or yum
sudo dnf install https://github.com/45Drives/cockpit-navigator/releases/download/v0.5.15/cockpit-navigator-0.5.15-1.el8.noarch.rpm
```
## Generic Installation from Source
1. Install Dependencies
```bash
# debian-like
apt install \
cockpit-bridge \
python3 \
rsync \
zip \
file \
coreutils \
inotify-tools \
make
# RHEL-like
dnf install \
cockpit-bridge \
python3 \
rsync \
zip \
file \
coreutils \
inotify-tools \
make
```
2. Clone git repo, build, and install
```bash
git clone https://github.com/45Drives/cockpit-navigator.git
cd cockpit-navigator
make
sudo make install
```
