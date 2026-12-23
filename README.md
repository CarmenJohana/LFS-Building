I will be building LFS within a Debian 12 distribution (the version for x86 architectures will be built). Taking into account the recommendations in the book, I have outlined here some preliminary concepts that should be clearly understood before proceeding with the installation and construction of the system.

## Some preliminary concepts

We will begin by discussing package managers in Linux-based distributions.

Package managers are tools used to handle the installation (and configuration) of software. In Debian, packages come in the `.deb` format. Developers may designate certain packages to be placed in separate sections—distinct from the "main" distribution—due to restrictive licensing or legal issues. These sections include:

- Contrib:
Packages in this category are licensed for use by the copyright holder, but they depend on other software that is not free.

- Non-Free:
Packages in this category are subject to onerous license conditions that restrict the use or redistribution of the software.

- Non-Free-Firmware:
This section is reserved for device firmware. Although packages in this area are subject to essentially the same underlying license restrictions as those in the "non-free" section, a special exception has been made for them: despite not meeting the Debian Free Software Guidelines (DFSG), packages in the "non-free-firmware" section are permitted to be included in official installation images.

It should be noted that the same packages may appear across different distributions, but with different version numbers.
