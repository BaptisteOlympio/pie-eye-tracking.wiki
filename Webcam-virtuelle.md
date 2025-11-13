# La webcam virtuelle
L'application utilise pour l'instant une caméra virtuelle sur l'ordinateur. On va pouvoir utiliser `FeatureExtraction` sur cette caméra virtuelle et mettre n'importe quelle frame sur cette caméra pour avec la même fonction, analyser les images ou les vidéos webcam.  

# Petit tuto pour permettre d'utiliser une caméra virtuelle.
Dans l'architecture de l'application, il est nécessaire de pouvoir créer une caméra virtuelle. Pour cela j'utilise le projet https://github.com/v4l2loopback/v4l2loopback. Sur linux, les webcams ont leur chemin d'accès, on peut les retrouver sur `/dev/video*`, `*` est un nombre. v4l2loopback va nous permettre de créer une webcam virtuelle à l'emplacement `/dev/video*`. On pourra ensuite écrire et lire dans cette webcam comme si c'était une vraie. 

## Prérequis
Pour directement installer v4l2loopback et l'utiliser, il faut que la distribution linux de **l'ordinateur hôte** supporte le traitement de périphérique de streaming. Si vous utiliser linux directement sur votre ordinateur, une machine virtuelle (comme VirtualBox) ou un mac, vous devriez avoir ce module nativement. Un des moyens de tester et de rentrer la commande `ls /dev/video*`, si vous avez des options écrites (`/dev/video5` par exemple) c'est bon (_à vérifier_). Si vous utiliser WSL, il faut installer les modules. **Tout ce tutoriel s'applique pour la machine hôte, pas pour les containers**, en effet, contrairement aux machines virtuelles qui ont leur prorpres OS indépendant de l'OS hôte, Docker utilise une partie de l'OS hôte pour fonctionner. Il faut donc rendre accessible l'utilisation de la webcam à l'OS hôte pour qu'il puisse la partager aux containers. Quelques ressources pour mieux comprendre : 
https://www.redhat.com/en/blog/architecting-containers-part-1-why-understanding-user-space-vs-kernel-space-matters 

## Cas WSL
Pour activer les caméras avec WSL, il ne faut pas installer des logiciels avec `apt-get` par exemple mais il faut modifier le kernel Linux de notre WSL. Je partage le commentaire sur un forum qui donne l'explication complète de comment modifier le kernel pour permettre l'utilisation des caméras : [réponse](https://askubuntu.com/a/1531449/2086341) https://askubuntu.com/a/1531449/2086341. 

The answer above works. However, the configurations in the GitHub repo are only available for several WSL versions. What if we want to compile other WSL versions, such as the latest one?

**Here, I give the common method to build a WSL kernel with USB and integrated camera drivers.** The version I tested is the latest version- `linux-msft-wsl-6.6.36.6`, but it should be available for most versions with minor differences.

I have tested this solution with the integrated camera on my PC.

I compile the WSL source code in WSL2 (Ubuntu 22.04)

### 1) Compile the WSL kernel with any version

Step1: Install the dependencies

```shell
# update package source
sudo apt update && sudo apt upgrade

# install dependencies according to the README file in the source code
sudo apt install build-essential flex bison dwarves libssl-dev libelf-dev cpio

# install dependencies for configuration, according to my experience
sudo apt install libncurses-dev
```

Step2: Get the source code. You can clone the repo, or download it from [the release page](https://github.com/microsoft/WSL2-Linux-Kernel/releases)

* Remember to put them into a Linux system (I put them into WSL2)

```shell
# enter a directory
cd ~

# Pour avoir sa version de wsl :
uname -a # Ma version : 5.15.167.4-microsoft-standard-WSL2

# clone the repo, for example, the tag "linux-msft-wsl-6.6.36.6" 
git clone --depth 1 -b linux-msft-wsl-6.6.36.6 https://github.com/microsoft/WSL2-Linux-Kernel.git

# enter the source directory
cd WSL2-Linux-Kernel
```

Step3. Config the WSL kernel with the command: `make menuconfig KCONFIG_CONFIG=Microsoft/config-wsl`

Then we can see a terminal GUI for configuration 
* `General setup` - `Local version`： add a suffix `-usb-add` for later version check (you can add your own suffix)
* `Device Drivers`-`Multimedia support`: change it to `*` status (press space key), and then enter its config (press enter key)
  * change `Filter media drivers`,`Autoselect ancillary drivers (tuners, sensors, i2c, spi, frontends)` to `*` status
  * change `Media device types` - `Cameras and video grabbers` to `*` status
  * change `Media drivers` - `Media USB Adapters` to `*` status, and then enter its config
    * change `GSPCA based webcams` and `USB Video Class (UVC)` to "M" status
    * enter `GSPCA based webcams`, change all USB camera drivers to `M` , because we don't know our camera mode type
* change `Device Drivers`-`USB support` to `*` status, and then enter its config
  * change `Support for Host-side USB` to `*` status
  * change `USB/IP support` to `*` status, and then change all its subitems to `*` status

Then, save them,and then exit with `Save` and `Exit` at the bottom

Step4: Build the kernel and install the modules

```shell
# compile the kernel
make KCONFIG_CONFIG=Microsoft/config-wsl -j$(nproc)

# compile all the modules according to the config file
sudo make KCONFIG_CONFIG=Microsoft/config-wsl modules -j$(nproc)
# install all the modules according to the config file
sudo make KCONFIG_CONFIG=Microsoft/config-wsl modules_install -j$(nproc)
``` 

Then, you will get the WSL kernel (./vmlinux); 

The modules are installed into the current system (/lib/modules/6.6.36.6-microsoft-standard-WSL2-usb-add+).

* Here, the current system is the current WSL subsystem (Distro).
* The modules are the parts that are marked `M` status in the configuration (Step 3)
* If the current subsystem (suppose it `Ubuntu-ROS`) is removed (unregistered), the modules (it contains USB camera drivers) will disappear, and other subsystems will also lose the modules; If WSL is restarted, you have to start the subsystem (`Ubuntu-ROS`) once to add the modules into WSL.
* I don't think you want to compile it again for the same issue. Backing up the WSL Distro is a solution. But, backing up the module folder is a better solution (See Section 4).

### 2) Replace the kernel with the default one

Now, you can copy the kernel into your Windows path and add the path to the WSL config file

* Step1: copy your kernel into your Windows path: `sudo cp ./vmlinux /mnt/c/WSL/kernel/`
* Step2: add the path into the `C:/Users/{your user name}/.wslconfig` (if this file doesn't exist, create a new one)

```txt
[wsl2]
kernel=C:\\WSL\\kernel\\vmlinux
```

* Step3: shutdown the WSL: `wsl --shutdown`
* Step4: enter the WSL and check the version: `uname -a`

If you see the suffix (`-usb-add`), it means you have succeeded. The WSL kernel should support USB, and integrated camera now. Ici c'est important de voir (`-usb-add`). Une fois ce n'était pas le cas, j'ai réouvert `make menuconfig KCONFIG_CONFIG=Microsoft/config-wsl` et j'ai vu que les modifications n'ont pas été enregistrées. Dans ce cas j'ai recommencé et j'ai vérifié que c'était bien sauvegarder. 

### 3) Camera Test

If you want to use cameras, you should share the camera with WSL. 

Firstly, you need to install [usbipd-win](https://github.com/dorssel/usbipd-win/releases)

Secondly, run the commands below on your Windows with Powershell.

```Powershell
# list all USB devices
usbipd list

# share your camera, suppose its BUSID is "1-6"
usbipd bind --busid 1-6 # this needs administration permission

# attach to WSL
usbipd attach --wsl --busid 1-6
```

Thirdly, enter WSL and run the commands below

```shell
ls /dev/video*
```

If you see any video devices with the command above, it means you have succeeded. Now, you can use the camera with OpenCV in WSL.

### 4) Backup your effort (j'ai zappé cette partie) 

Compiling the kernel and modules is complicated and time-consuming (1 hour +). So, backing up the result is important.

Firstly, save the WSL kernel (`vmlinux` file).

Secondly, back up the modules.

```shell
# package the modules folder to a .tar.gz file
tar -zcvf ~/module.tar.gz /lib/modules/6.6.36.6-microsoft-standard-WSL2-usb-add+/
```

**How to restore the modules?**

Release the file `modules.tar.gz` to any WSL subsystem (Distro). After you shut down WSL, enter WSL again. The modules will be loaded into WSL automatically.

Voilà, si tous se passe bien vous avez activé le (ou les) module(s) qui permettent d'utiliser les caméras. 

## V4l2loopback
On passe à l'installation de v4l2loopback. 
Le projet github : https://github.com/v4l2loopback/v4l2loopback.git puis suivre l'installation dans le README. Si `make` vous crée `v4l2loopback.ko` c'est bon.
Suivre la section INSTALL puis RUN.

Normalement un nouveau device dans `/dev/video*` est apparu. La commande `v4l2-ctl --list-devices` permet d'avoir des informations sur les entrées vidéos : 
```shell
v4l2-ctl --list-devices
Dummy video device (0x0000) (platform:v4l2loopback-000):
        /dev/video0
```

# Ecrire et lire la webcam virtuelle

