# Welcome to the GeckoLinux project wiki!

## How to create a bootable GeckoLinux USB key

### In Windows:

- http://wiki.rosalab.com/en/index.php/ROSA_ImageWriter
- http://www.osforensics.com/tools/write-usb-images.html

> ***Important note:*** **The "Rufus" tool for Windows is NOT recommended due to many reports of failure.**

### In Linux:

- http://wiki.rosalab.com/en/index.php/ROSA_ImageWriter
- https://en.opensuse.org/SDB:Live_USB_stick#Using_SUSE_Studio_Image_Writer


## GeckoLinux Live Media Usernames and Passwords

- **username:** linux / **password:** linux
- **username:** root / **password:** linux


## How to Install GeckoLinux:

- Search for “install” in the start menu or on the desktop.


## How to Install non-English Languages

- Run the "Language Installer" icon on the desktop or in the applications menu, --or-- run `language-installer.sh` from a terminal.


## How to Update GeckoLinux

### Updates within the same major openSUSE version:
![YaST Add/Remove Software](https://cloud.githubusercontent.com/assets/2692138/21301922/c0bbd1f2-c57f-11e6-805c-a91425024f19.png)

### Updating to a major new openSUSE release:
1. Open the YaST ***Software Repositories*** tool.
2. For each enabled repository, click ***Edit*** and change the version number in ***Repository Name*** and ***URL of the Repository***.
![](https://user-images.githubusercontent.com/2692138/40886436-75fca40e-66fd-11e8-96a0-26642acd2923.png)
     - Note: Please change the main openSUSE Leap OSS repository to: `https://download.opensuse.org/distribution/leap/15.0/repo/oss/`
3. Open a terminal, and run: `sudo zypper dup`


## Version Numbering

- Here is an example version number: **421.151112.0**
  - The **421** indicates the major openSUSE version on which this GeckoLinux spin is based, in this case version **42.1**, 
  - The **.151112** part indicates that it was created on the year 2015 on the 12th day of November.
  - The last digit will normally be **.0**, unless I have to publish multiple revisions on the same day.