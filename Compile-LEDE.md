Instructions on how to create the compile environment on ubuntu 64bits machine and Compile LEDE for Kimax U35WF

Pre-requisites
------
+ 64bits Debian or Ubuntu Machine

### Create an LXC container ###
Create a dev environment using an LXC container with Debian:

```bash
sudo lxc-create -t debian -n lede
sudo lxc-stop -n lede --kill
sudo chroot /var/lib/lxc/lede/rootfs
apt-get update
apt-get install sysvinit-core curl nano
exit
echo "lxc.aa_profile = unconfined" | sudo tee -a /var/lib/lxc/lede/config
```

To run some command you can do:
```bash
sudo lxc-start -d -n lede
sudo lxc-attach -n lede -- apt-get update
```

To have a full terminal you can do (user root password root):
```bash
sudo lxc-start -d -n lede
sudo lxc-console -n lede -t 1
```
### Prepare the LXC container ###
Make some adjustments inside LXC container
```bash
nano /etc/apt/sources.list
deb [arch=amd64] http://http.debian.net/debian          jessie         main contrib non-free
deb [arch=amd64] http://http.debian.net/debian          unstable         main contrib non-free
deb [arch=amd64] http://security.debian.org/ jessie/updates main contrib non-free
deb-src http://ftp.br.debian.org/debian/ jessie main contrib non-free
deb-src http://ftp.br.debian.org/debian/ unstable main contrib non-free
```

```bash
nano /etc/apt/preferences.d/main
Package: * 
Pin: release a=stable 
Pin-Priority: 900

Package: *
Pin: release a=jessie
Pin-Priority: 600

Package: * 
Pin: release a=unstable 
Pin-Priority: 100
```

```bash
nano /etc/apt/apt.conf.d/70debconf
// Pre-configure all packages with debconf before they are installed.
// If you don't like it, comment it out.
DPkg::Pre-Install-Pkgs {"/usr/sbin/dpkg-preconfigure --apt || true";};
APT::Default-Release "jessie";
```

```bash
apt-get update 
apt-get install build-essential libncurses5-dev gawk git subversion libssl-dev gettext unzip zlib1g-dev file python wget g++
#apt-get install gcc-multilib flex git-core 
```

```bash
cat > ~/.quiltrc <<EOF
QUILT_DIFF_ARGS="--no-timestamps --no-index -p ab --color=auto"
QUILT_REFRESH_ARGS="--no-timestamps --no-index -p ab"
QUILT_SERIES_ARGS="--color=auto"
QUILT_PATCH_OPTS="--unified"
QUILT_DIFF_OPTS="-p"
EDITOR="nano"
EOF
```


Compiling from LEDE sources
------


### Get the sources ###


```bash
mkdir ~/reboot; cd ~/reboot
git clone -b lede-17.01 --single-branch https://github.com/arvati/lede-U35WF.git
mkdir ~/trunk; cd ~/trunk
git clone -b master --single-branch https://github.com/arvati/lede-U35WF.git
cd ~/
# to update again from repo use this command
cd ~/reboot/lede-U35WF
git pull
cd ~/trunk/lede-U35WF
git pull
```


### Get package sources ###

```bash
./scripts/feeds update -a
./scripts/feeds install -a
```

### Config you compilation ###

run make menuconfig and set "Target System", "Subtarget", "Target Profile";
```bash
echo CONFIG_TARGET_ramips=y >> .config 
echo CONFIG_TARGET_ramips_mt7620=y >> .config
```

```bash
wget -O diffconfig https://downloads.lede-project.org/releases/17.01.0/targets/ramips/mt7620/config.seed
cp diffconfig .config # write changes to .config from diffconfig

make defconfig # expand to full config
make menuconfig
make download
make prereq
```
run make defconfig;
```bash
./scripts/diffconfig.sh > diffconfig
```

### Run you compilation ###

run make V=s (build LEDE with console logging, you will look where build failed.).
```bash
make dirclean
unset SED
export FORCE_UNSAFE_CONFIGURE=1
make -j 2 V=s 2>&1 | tee build.log | grep -i error
```

### Upload changes ###
Cheat codes to upload changes to github again
```bash
git add .
git commit 
git push
```

### Reference ###
* https://lede-project.org/docs/guide-developer/use-buildsystem
* You must select a target before "make defconfig" = https://forum.openwrt.org/viewtopic.php?pid=140470#p140470