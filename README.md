# Arch Linux Installation Guide
## Encrypted BTRFS Setup with KDE Plasma and NVIDIA Drivers

This guide provides a complete installation process for Arch Linux with full disk encryption using LUKS, BTRFS filesystem with subvolumes, KDE Plasma desktop environment, and NVIDIA graphics drivers.

## Prerequisites
- Arch Linux ISO booted on target system
- UEFI system (64-bit)
- Internet connection
- Basic familiarity with Linux command line

## System Overview
- **Encryption**: LUKS encryption for root partition
- **Filesystem**: BTRFS with subvolumes (@, @home)
- **Desktop Environment**: KDE Plasma
- **Graphics**: NVIDIA drivers
- **Bootloader**: GRUB with encryption support
- **Additional Features**: ZRAM, auto-cpufreq, Timeshift snapshots

---

## Phase 1: Pre-Installation Setup

### 1. Set System Time and Timezone
```bash
timedatectl status
timedatectl set-timezone Asia/Tehran
timedatectl set-ntp true
```

### 2. Verify UEFI Boot Mode
```bash
cat /sys/firmware/efi/fw_platform_size
# Should return 64 for 64-bit UEFI
```

### 3. Check Available Disks
```bash
lsblk
```

## Phase 2: Disk Partitioning and Encryption

### 4. Partition the Disk
```bash
cfdisk /dev/sda
```
**Recommended partition scheme:**
- `/dev/sda1`: EFI System Partition (512MB, Type: EFI System)
- `/dev/sda2`: Swap partition (4-8GB, Type: Linux swap)
- `/dev/sda3`: Root partition (remaining space, Type: Linux filesystem)

### 5. Setup LUKS Encryption
```bash
# Encrypt the root partition
cryptsetup luksFormat /dev/sda3

# Open the encrypted partition (replace [NAME] with desired name, e.g., "cryptroot")
cryptsetup open /dev/sda3 [NAME]
```

### 6. Format Filesystems
```bash
# Format encrypted root partition with BTRFS
mkfs.btrfs /dev/mapper/[NAME]

# Format EFI partition
mkfs.fat -F 32 /dev/sda1
```

## Phase 3: BTRFS Subvolumes Setup

### 7. Create BTRFS Subvolumes
```bash
# Mount the encrypted partition
mount /dev/mapper/[NAME] /mnt
cd /mnt

# Create subvolumes
btrfs subvolume create @
btrfs subvolume create @home

# Unmount and remount with subvolumes
cd /
umount /mnt

# Mount root subvolume
mount -o noatime,compress=zstd,space_cache=v2,subvol=@ /dev/mapper/[NAME] /mnt

# Create directories and mount other partitions
mkdir /mnt/{boot,home}
mount -o noatime,compress=zstd,space_cache=v2,subvol=@home /dev/mapper/[NAME] /mnt/home
mount /dev/sda1 /mnt/boot
```

## Phase 4: Base System Installation

### 8. Update Mirror List
```bash
reflector -c Germany -a 12 -f 12 -l 10 --sort rate --save /etc/pacman.d/mirrorlist
```

### 9. Install Base System
```bash
pacstrap -K /mnt base linux linux-headers linux-lts linux-lts-headers linux-firmware
```

### 10. Generate Filesystem Table
```bash
genfstab -U /mnt >> /mnt/etc/fstab
```

### 11. Enter the New System
```bash
arch-chroot /mnt
```

## Phase 5: System Configuration

### 12. Configure Timezone and Locale
```bash
# Set timezone
ln -sf /usr/share/zoneinfo/Asia/Tehran /etc/localtime
hwclock --systohc

# Install text editor
pacman -S vim

# Configure locale
vim /etc/locale.gen
# Uncomment: en_US.UTF-8 UTF-8

locale-gen
echo "LANG=en_US.UTF-8" > /etc/locale.conf
```

### 13. Set Hostname and Root Password
```bash
# Set hostname (replace [HOSTNAME] with your desired hostname)
echo "[HOSTNAME]" > /etc/hostname

# Set root password
passwd
```

### 14. Create User Account
```bash
# Create user (replace [USERNAME] with your desired username)
useradd -m -G wheel -s /bin/bash [USERNAME]
passwd [USERNAME]

# Install and configure sudo
pacman -S sudo
echo "[USERNAME] ALL=(ALL) ALL" | EDITOR='tee' visudo -f /etc/sudoers.d/[USERNAME]
```

## Phase 6: Desktop Environment Installation

### 15. Install KDE Plasma
```bash
pacman -S xorg plasma kde-applications
# When prompted, select: 1,1,2,2,1,1,30 (or adjust based on your preferences)

# If mirror errors occur, update mirrors:
# reflector --latest 20 --protocol https --sort rate --save /etc/pacman.d/mirrorlist
```

### 16. Install Additional Desktop Components
```bash
sudo pacman -S konsole ttf-liberation sddm nvidia nvidia-utils flatpak
sudo pacman -S xdg-desktop-portal xdg-desktop-portal-kde nvidia-settings
```

### 17. Configure Display Manager
```bash
sudo mkdir -p /etc/sddm.conf.d
echo -e "[X11]\nSession=plasma.desktop" | sudo tee /etc/sddm.conf.d/10-x11.conf
touch /usr/share/xsessions/plasma.desktop
```

## Phase 7: Kernel and Boot Configuration

### 18. Configure Initramfs
```bash
vim /etc/mkinitcpio.conf
```
**Edit the following lines:**
```
MODULES=(btrfs nvidia nvidia_modeset nvidia_uvm nvidia_drm)
HOOKS=(base udev autodetect microcode modconf kms keyboard keymap consolefont block encrypt filesystems fsck)
```

```bash
mkinitcpio -P
```

### 19. Install and Configure GRUB
```bash
# Install GRUB and related packages
pacman -S grub efibootmgr btrfs-progs
pacman -S intel-ucode  # Use amd-ucode for AMD processors

# Install GRUB
grub-install --target=x86_64-efi --efi-directory=/boot --bootloader-id=GRUB
grub-mkconfig -o /boot/grub/grub.cfg

# Get UUID of encrypted partition
blkid /dev/sda3
# Copy the UUID value
```

### 20. Configure GRUB for Encryption
```bash
vim /etc/default/grub
```
**Update the following line (replace UUID and mapper name):**
```
GRUB_CMDLINE_LINUX_DEFAULT="loglevel=3 cryptdevice=UUID=your-uuid-here:your-mapper-name root=/dev/mapper/your-mapper-name quiet"
```

```bash
grub-mkconfig -o /boot/grub/grub.cfg
```

## Phase 8: System Services

### 21. Enable Essential Services
```bash
pacman -S networkmanager
systemctl enable NetworkManager
systemctl enable bluetooth
systemctl enable reflector.timer
pacman -S reflector
systemctl enable sddm
```

### 22. Complete Installation
```bash
exit
umount -R /mnt
reboot
```

## Phase 9: Post-Installation Setup

### 23. Optional: SSH Setup
```bash
pacman -S openssh
systemctl enable sshd
systemctl start sshd
```

### 24. Install AUR Helper (yay)
```bash
sudo pacman -S --needed git base-devel
git clone https://aur.archlinux.org/yay.git
cd yay
makepkg -si
```

### 25. Configure ZRAM
```bash
pacman -S zram-generator
sudo mkdir -p /etc/systemd/zram-generator.conf.d
sudo nano /etc/systemd/zram-generator.conf
```
**Add the following content:**
```
[zram0]
zram-size = ram / 4
compression-algorithm = zstd
```

```bash
sudo systemctl daemon-reexec
sudo systemctl start systemd-zram-setup@zram0.service
```

### 26. Configure Swap
```bash
sudo mkswap /dev/sda2
sudo swapon -p 10 /dev/sda2
swapon --show
```

### 27. Install Performance and Backup Tools
```bash
# CPU frequency scaling
yay -S auto-cpufreq
sudo systemctl enable --now auto-cpufreq.service

# Backup solution
yay -S timeshift timeshift-autosnap
sudo timeshift --create --comment "Initial System Setup" --tags D

# Enable BTRFS quotas for snapshots
sudo btrfs quota enable /
sudo btrfs quota enable /home
```

### 28. Configure Dual Boot (Optional)
```bash
pacman -S os-prober
sudo vim /etc/default/grub
# Uncomment: GRUB_DISABLE_OS_PROBER=false

sudo os-prober
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

## Important Notes

⚠️ **Security Reminders:**
- Keep your LUKS encryption password safe and secure
- Consider creating a backup of your LUKS headers
- Test your system thoroughly before using it for important work

🔧 **Customization Tips:**
- Replace `[NAME]`, `[HOSTNAME]`, and `[USERNAME]` with your preferred values
- Adjust partition sizes based on your storage needs
- Modify timezone and locale settings as needed
- Consider additional software packages for your workflow

📱 **Troubleshooting:**
- If installation fails, check mirror connectivity with the reflector command
- For NVIDIA issues, ensure secure boot is disabled
- BTRFS snapshots with Timeshift provide easy system recovery options

## Post-Installation Recommendations

1. **Update the system**: `sudo pacman -Syu`
2. **Install essential applications**: browsers, media players, development tools
3. **Configure Flatpak**: `flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo`
4. **Set up automatic snapshots**: Configure Timeshift for regular system backups
5. **Customize KDE Plasma**: Adjust themes, widgets, and shortcuts to your preference

---

**Installation Complete!** 🎉

You now have a fully encrypted Arch Linux system with KDE Plasma, optimized for performance and reliability.