The barest essential commands, assuming everything works perfectly for a non uefi system with a wired connection

### VM settings
- 2048 Memory size
- 20 GB harddrive
- Go into settings, add iso as optical drive in storage section
- Manually add an extra cpu core

### Update system clock
- `timedatectl set-ntp true # (hit enter after Reached target System Time Syncronized)`

### Partition drive
- `fdisk /dev/sda`
    - n, p, \<enter\>, \<enter\>, +2G
    - n, p, \<enter\>, \<enter\>, \<enter\>
    - w

### Format partitions
- `mkfs.ext4 /dev/sda2`
- `mkswap /dev/sda1`

### Mount partitions
- `mount /dev/sda2 /mnt`
- `swapon /dev/sda1`

### Update mirror list
- `reflector --country Australia --protocol http,https --sort rate --download-timeout 20 --save /etc/pacman.d/mirrorlist`

### Install
- `pacstrap /mnt base base-devel linux linux-firmware vi wget networkmanager grub`

### Fstab
- `genfstab -U /mnt >> /mnt/etc/fstab`

### Chroot
- `arch-chroot /mnt`

### Time zone
- `ln -sf /usr/share/zoneinfo/Australia/Melbourne /etc/localtime`
- `hwclock --systohc`

### Locale
- `vi /etc/locale.gen`
    - uncomment en_AU.UTF-8 UTF-8
- `vi /etc/locale.conf`
    - write `LANG=en_AU.UTF-8`
- `locale-gen`

### Network configuration
- `vi /etc/hostname`
    - write `Rido`
- `vi /etc/hosts`
    - write
    - `127.0.0.1    localhost`
    - `::1	    localhost`
    - `127.0.1.1    Rido.localdomain Rido`

### Root password
- `passwd`
    - Sup3r5trong9assword

### Installing boot loader
- `grub-install /dev/sda`
- `grub-mkconfig -o /boot/grub/grub.cfg`

### Restart
- `exit`
- `reboot`
- `choose existing os`

### Login
- `root`
- `Sup3r5trong9assword`

### Enable the internet
- `systemctl enable NetworkManager.service`
- `systemctl start NetworkManager.service`

### Create User
- `useradd -m mrbones`
- `passwd mrbones`
    - Sup3r5trong9assword

### Mod user
- `usermod -aG wheel mrbones`
- `visudo`
    - uncomment %wheel ALL=(ALL) NOPASSWD: ALL

### Switch user
- `su mrbones`

### Now the fun can begin --------------------------------------------------------