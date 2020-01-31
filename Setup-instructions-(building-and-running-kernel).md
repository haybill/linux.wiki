Setting up a Ubuntu 16.04 environment that can compile and run the 4.4 Linux kernel with the 1st iteration of the OCFS2-DAX.

1. Install Ubuntu 16.04
2. Setup networking so you can install additional packages/etc and update the system
   1. sudo apt-get update
   2. sudo apt-get upgrade
3. Setup the kernel build tools
   1. Setup some source packages in /etc/apt/apt.conf
   2. sudo apt-get build-dep linux linux-image-$(uname -r)
   3. sudo apt-get install git htop vim libncurses-dev flex bison openssl libssl-dev dkms libelf-dev libudev-dev libpci-dev libiberty-dev autoconf
4. Set the Linux kernel source code
   1. Get the Linux kernel source code: git clone https://github.com/haybill/linux.git ocfs2-linux
   2. cd ~/ocfs2-linux/
   3. git checkout ocfs2-dax-v4.4
5. Create a kernel configuration
   1. Leverage the existing Ubuntu 16.04 kernel config: cp /boot/config-4.15.0-45-generic .config
   2. make olddefconfig
6. Build the kernel: make -j`nproc`
7. Build the ndctl tool from source
   1. cd ~
   2. sudo apt-get install -y git gcc g++ autoconf automake asciidoc asciidoctor bash-completion xmlto libtool pkg-config libglib2.0-0 libglib2.0-dev doxygen graphviz pandoc libncurses5 libkmod2 libkmod-dev libudev-dev uuid-dev libjson-c-dev libkeyutils-dev
   3. unset http_proxy
   4. unset https_proxy
   5. git clone https://github.com/pmem/ndctl
   6. cd ndctl/
   7. sudo ./autogen.sh
   8. sudo ./configure CFLAGS='-g -O2' --prefix=/usr/local --sysconfdir=/etc --libdir=/usr/local/lib64
   9. sudo make
   10. sudo make install
8. Setup mem-reserve
   1. cd ~
   2. git clone https://github.com/FabricAttachedMemory/mem-reserve.git
   3. cd mem-reserve/
   4. sudo ./setup.py install
9. Setup GRUB to have kernel emulate nvdimms
   1. mem-reserve -r 1G
   2. sudo vi /etc/default/grub 
   3. sudo update-grub
10. Install the 4.4 kernel
    1. cd ~/ocfs2-linux/
    2. sudo make INSTALL_MOD_STRIP=1 modules_install
    3. sudo make install
11. Boot into the 4.4 kernel: sudo reboot
12. Setup ext4 DAX
    1. verify: grep memmap /proc/cmdline 
    2. verify: dmesg | grep "type 12"
    3. lsblk
    4. sudo mkfs.ext4 -F /dev/pmem0 
    5. sudo mkdir -p /mnt/ext4-pmem0
    6. sudo mount -o dax /dev/pmem0 /mnt/ext4-pmem0
