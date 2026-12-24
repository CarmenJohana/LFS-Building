## Errata and Security Advisories [Author's observation]

The software used to create an LFS system is constantly being updated and enhanced. Security warnings and bug fixes may become available after the LFS book has been released. To check whether the package versions or instructions in this release of LFS need any modifications—to repair security vulnerabilities or to fix other bugs—please visit https://www.linuxfromscratch.org/lfs/errata/13.1-systemd/ before proceeding with your build. You should note any changes shown and apply them to the relevant sections of the book as you build the LFS system. 

In addition, the Linux From Scratch editors maintain a list of security vulnerabilities discovered after a book has been released. To read the list, please visit https://www.linuxfromscratch.org/advisories/ before proceeding with your build. You should apply the changes suggested by the advisories to the relevant sections of the book as you build the LFS system. And, if you will use the LFS system as a real desktop or server system, you should continue to consult the advisories and fix any security vulnerabilities, even when the LFS system has been completely constructed

## Preliminaries

I will be building LFS within a Debian 12 distribution (the version for x86 architectures will be built). Taking into account the recommendations in the book, I have outlined here some preliminary concepts that should be clearly understood before proceeding with the installation and construction of the system.

## Some preliminar concepts

## Processes, systemd and jorunalctl

- https://documentation.suse.com/es-es/sle-micro/6.0/html/Micro-systemd-basics/index.html


## Packages

**A brief review about package managers:**
- https://apuntes.de/linux-certificacion-lpi/apt-vs-dpkg/
- https://www.geeksforgeeks.org/linux-unix/understanding-package-managers-and-systemctl/
- https://www.awh.hu/en/kb/linux/installing-a-specific-package-version-with-apt-get?srsltid=AY6E962mW0HAOahORjlkdrY3KA64hp8eMMSGcO9ybO2_ncqRHpYO8mbA

We will begin by discussing package managers in Linux-based distributions.

Package managers are tools used to handle the installation (and configuration) of software. In Debian, packages come in the `.deb` format. Developers may designate certain packages to be placed in separate sections—distinct from the "main" distribution—due to restrictive licensing or legal issues. These sections include:

- Contrib:
Packages in this category are licensed for use by the copyright holder, but they depend on other software that is not free.

- Non-Free:
Packages in this category are subject to onerous license conditions that restrict the use or redistribution of the software.

- Non-Free-Firmware:
This section is reserved for device firmware. Although packages in this area are subject to essentially the same underlying license restrictions as those in the "non-free" section, a special exception has been made for them: despite not meeting the Debian Free Software Guidelines (DFSG), packages in the "non-free-firmware" section are permitted to be included in official installation images.

It should be noted that the same packages may appear across different distributions, but with different version numbers.


## Symbolic links

Whereas a normal link is a filename-plus-pointer entry in a directory list, a symbolic link is a specially marked file containing the name of another file. In other words, a symbolic link has a filename-plus-pointer entry in a directory, and the file referred to by the pointer contains a string that names another file. This latter file is often called the **target** of the symbolic link, and it is common to say that the symbolic link "points" or "refers" to the target file. When a pathname is specified in a system call, in most circumstances, the kernel automatically **dereferences** (or synonymously, follows) each symbolic link in the pathname, replacing it with the filename to which it points. This process may happen recursively if the target of a symbolic link is itself a symbolic link. (The kernel imposes limits on the number of dereferences to handle the possibility of circular chains of symbolic links.) If a symbolic link refers to a file that doesn’t exist, it is said to be a **dangling link**.

Often **hard link** and **soft link** are used as alternative terms for normal and symbolic links. The reasons for having two different types of links are explained in Chapter 18 of the book The Linux Programming Interface.


### How to create, modify and delete symbolic links?

#### References:

- https://askubuntu.com/questions/801770/how-to-find-the-symlink-of-a-program
- https://www.geeksforgeeks.org/linux-unix/soft-hard-links-unixlinux/
- https://stackoverflow.com/questions/68617354/how-to-change-the-default-bin-sh-to-bin-bash-on-opening-cli-for-selected-conta

At the beginning of the book, the author provides some recommendations regarding the software required to build LFS. Specifically, it is mentioned that `/bin/sh` should be a symbolic or hard link to `bash`.

I created the symbolic link using the command `ln -sf /bin/bash /bin/sh` (which also removed the existing symbolic link from `/bin/sh` to `dash`). Then, I realized that I had accidentally deleted `/usr/bin/bash` by creating symbolic links in a reckless, indiscriminate manner—a lesson learned! Based on what I’ve read, this means that I also deleted /bin/bash, given that, due to the way Debian is structured, /bin and /usr/bin point to the same files. And indeed... when I checked for /bin/bash, the system indicated that the file no longer existed.

I had to seek help (one of the links I found was this one: https://unix.stackexchange.com/questions/399630/bash-was-overwritten-using-dash-apt-get-reinstall-install-bash-returns-an-er). It turned out that I needed to restore the symbolic link from /bin/sh to dash, verify that sh was working, and then modify the scripts /var/lib/dpkg/info/bash.prerm and /var/lib/dpkg/info/bash.postinst so that they would use /bin/sh as the interpreter. Finally, I recovered the program by running 'sudo apt install --reinstall bash'. 

In the end, I recreated the link from /bin/sh to /bin/bash, and by using `readlink /bin/sh`, I was able to verify that it pointed to where it needed to.

## Recommended links

- http://catb.org/~esr/faqs/smart-questions.html

