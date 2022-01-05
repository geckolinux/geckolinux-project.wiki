# Welcome to the GeckoLinux project wiki!

## How to create a bootable GeckoLinux USB stick

### In Windows:

1. https://etcher.io
2. https://www.ventoy.net/en/index.html
3. http://wiki.rosalab.com/en/index.php/ROSA_ImageWriter

> ***Important note:*** **The "Rufus" and "LinuxLive USB Creator (LiLi)" tools for Windows are NOT recommended due to many reports of failure.**

### In Linux:

- https://etcher.io
- http://wiki.rosalab.com/en/index.php/ROSA_ImageWriter
- https://en.opensuse.org/SDB:Live_USB_stick#Using_SUSE_Studio_Image_Writer
- https://www.ventoy.net/en/index.html
- ***Advanced users only:*** `sudo dd if=GeckoLinux_xxxxxxxxxxxxxxxxx.iso of=/dev/sdX` 


## How to rollback to a snapshot

After booting into the desired snapshot from the GRUB bootloader, run the following command in a terminal:

`sudo snapper --ambit classic rollback`

And then reboot the system with the default GeckoLinux bootloader entry.

After the first rollback operation, subsequent rollbacks will no longer require the `--ambit classic` flag.


## How to Install non-English Languages

1. Run the "Language Installer" icon on the desktop or in the applications menu, --or-- run `language-installer.sh` from a terminal.
2. Open the YaST ***Software*** manager, and open the ***Languages*** tab to install spellcheck, grammar, and miscellaneous other language packages for your language:
![](https://user-images.githubusercontent.com/2692138/40886524-27f30918-66ff-11e8-9db9-0dc777191b77.png)
- Open the YaST ***Language*** tool, and change the ***Primary Language*** of the system, if desired:
![](https://user-images.githubusercontent.com/2692138/40886525-2cb9ed72-66ff-11e8-96cb-1d5752e65984.png)
3. In systems with:
     - Cinnamon, Mate, XFCE, LXQt, or Budgie desktop:
          1. Select your language at the login manager screen, and log in to your desktop.
             ![](https://user-images.githubusercontent.com/2692138/88824226-b117ae80-d18b-11ea-9313-8891f9729f1b.png)
             ![](https://user-images.githubusercontent.com/2692138/88824238-b4ab3580-d18b-11ea-8ec3-f3858a45acad.png)
          1. If the language does not change, please reboot the system and log in again.
     - Gnome or Plasma desktop:
          1. Change the language of your user account in the desktop environment's settings


## How to Update GeckoLinux

### Updating GeckoLinux *Rolling*:

Open a terminal, and run: `sudo zypper dup`

### Updates to GeckoLinux *Static* within the same major openSUSE version:
![YaST Add/Remove Software](https://cloud.githubusercontent.com/assets/2692138/21301922/c0bbd1f2-c57f-11e6-805c-a91425024f19.png)

### Updating GeckoLinux *Static* to a major new openSUSE release:
1. Open the YaST ***Software Repositories*** tool, and for each enabled repository click ***Edit*** and change the version number in ***Repository Name*** and ***URL of the Repository***.
![](https://user-images.githubusercontent.com/2692138/40886436-75fca40e-66fd-11e8-96a0-26642acd2923.png)
     - Note: Please change the main openSUSE Leap OSS repository to: `https://download.opensuse.org/distribution/leap/15.0/repo/oss/`
3. Open a terminal, and run: `sudo zypper dup`


## GeckoLinux Live Media Usernames and Passwords

- **username:** `linux` &nbsp;&nbsp; **password:** *[none]*
- **username:** `root` &nbsp;&nbsp;&nbsp; **password:** *[none]*


## Version Numbering

- Here is an example of a *STATIC* version number: **150.180607.0**
  - The **150** indicates the major openSUSE version on which this GeckoLinux spin is based, in this case version **15.0** 
  - The **.180607** part indicates that it was created on the year 2018 on the 7th day of June.
  - The last digit will normally be **.0**, unless I have to publish multiple revisions on the same day.
- Here is an example of a *ROLLING* version number: **999.180607.0**
  - The **999** indicates that this GeckoLinux spin is based on openSUSE Tumbleweed. 
  - The **.180607** part indicates that it was created on the year 2018 on the 7th day of June.
  - The last digit will normally be **.0**, unless I have to publish multiple revisions on the same day.