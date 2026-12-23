## Errata and Security Advisories [Author's observation]

The software used to create an LFS system is constantly being updated and enhanced. Security warnings and bug fixes may become available after the LFS book has been released. To check whether the package versions or instructions in this release of LFS need any modifications—to repair security vulnerabilities or to fix other bugs—please visit https://www.linuxfromscratch.org/lfs/errata/13.1-systemd/ before proceeding with your build. You should note any changes shown and apply them to the relevant sections of the book as you build the LFS system. 

In addition, the Linux From Scratch editors maintain a list of security vulnerabilities discovered after a book has been released. To read the list, please visit https://www.linuxfromscratch.org/advisories/ before proceeding with your build. You should apply the changes suggested by the advisories to the relevant sections of the book as you build the LFS system. And, if you will use the LFS system as a real desktop or server system, you should continue to consult the advisories and fix any security vulnerabilities, even when the LFS system has been completely constructed

## Preliminaries

I will be building LFS within a Debian 12 distribution (the version for x86 architectures will be built). Taking into account the recommendations in the book, I have outlined here some preliminary concepts that should be clearly understood before proceeding with the installation and construction of the system.

## Some preliminar concepts

We will begin by discussing package managers in Linux-based distributions.

Package managers are tools used to handle the installation (and configuration) of software. In Debian, packages come in the `.deb` format. Developers may designate certain packages to be placed in separate sections—distinct from the "main" distribution—due to restrictive licensing or legal issues. These sections include:

- Contrib:
Packages in this category are licensed for use by the copyright holder, but they depend on other software that is not free.

- Non-Free:
Packages in this category are subject to onerous license conditions that restrict the use or redistribution of the software.

- Non-Free-Firmware:
This section is reserved for device firmware. Although packages in this area are subject to essentially the same underlying license restrictions as those in the "non-free" section, a special exception has been made for them: despite not meeting the Debian Free Software Guidelines (DFSG), packages in the "non-free-firmware" section are permitted to be included in official installation images.

It should be noted that the same packages may appear across different distributions, but with different version numbers.
