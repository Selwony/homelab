# Homeserver: removing AMP

## Hardware and OS
An old Dell Inspiron 15 5567 laptop turned into a home server running Ubuntu Server 26.04 LTS, managed over SSH.
It hosted the AMP panel (CubeCoders) with a Minecraft server (Homestead, Forge 1.20.1).

## Goal
Shut down the Minecraft server and prepare the machine for learning Linux administration.

## Steps

### 1. World backup
Copied the world directory to Google Drive and shared it with the players.

### 2. Stopping the instances
```bash
sudo -u amp -i      # switch to the amp user
ampinstmgr -l       # list instances and their status
```
Stopped instances: `trojca01` (Minecraft) and `ADS01` (panel).

### 3. Disabling systemd units
```bash
systemctl | grep amp                      # active AMP units
systemctl stop ampfirewall.timer ampinstmgr.service amptools-update.path
systemctl list-unit-files | grep amp      # what starts on boot
```
Then ran `systemctl disable` on the AMP units that were `enabled`.

### 4. Removing the package
```bash
sudo apt purge ampinstmgr    # package and its config files
sudo apt autoremove          # unused dependencies
```

### 5. Removing the user and data
```bash
sudo du -sh /home/amp            # size of the data
sudo loginctl disable-linger amp
sudo loginctl terminate-user amp
sudo userdel -r amp              # user and home directory
```

## Problems and lessons learned
- `userdel` refused because a `systemd --user` process of `amp` was still running (checked with `ps -fp <PID>`). Lingering lets user services run without a login.
- `systemctl stop` only lasts until reboot; `disable` turns off autostart.
- `du` without `sudo` skips directories it cannot read and reports too little.
- `apt list` without `--installed` also shows packages that are not installed.
- `purge` removes package configuration, but not data in home directories.
- Before `autoremove` I confirmed the system boots via UEFI and has `grub-efi`, because `grub-pc-bin` was on the list.

## Result
Removed about 65 GB of data; 87 GB of free space available.
