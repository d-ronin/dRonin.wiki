# Linux: Building and Packaging #

This page describes the procedures for setting up a Linux machine to compile _dRonin_ software (GCS, firmware and complete packages).

## Prerequisites ##

### Ubuntu/Debian ###

Make sure your package manager is up to date

	sudo apt-get update

You'll need a host compiler (gcc/g++), build-related tools (make, patch, gdb) and wget & git for retrieving files from the Internet.  Also, ccache makes builds considerably faster.

	sudo apt-get install build-essential gdb wget debhelper ccache git

If you are running a 64-bit version of Ubuntu, you'll also need to install 32-bit compatibility libraries. You can tell if you have a 64-bit version by running this:

	uname -m

If it says 'x86_64' then you have a 64-bit install and you need to run this to get 32 bit libraries, which are necessary to run the gnu-arm-eclipse tools.

	sudo apt-get install gcc-multilib

Finally, install libraries that are necessary to compile GCS:

        sudo apt-get install zlib1g-dev libusb-1.0-0-dev libudev-dev libgl1-mesa-dev

Also, you'll need these QT5 modules for compiling all the GUI tools and main application. 

       sudo apt-get install qtdeclarative5-dev libqt5svg5-dev qtmultimedia5-dev libqt5xmlpatterns5-dev libqt5serialport5-dev

### Fedora ###

        sudo dnf install libstdc++.i686 arm-none-eabi-binutils-cs gcc-c++ ccache

You may need to replace "dnf" by "yum" if you're using an older or newer version.

Other packages needed to build "make standalone" on Fedora:

        sudo dnf install libusb-devel qt5-qtdeclarative-devel qt5-qtimageformats qt5-qtserialport-devel qt5-qtsvg-devel qt5-qtxmlpatterns-devel SDL-devel systemd-devel zlib-devel

## Creating a workspace directory ##

You'll need to chose a directory that will hold your entire workspace. The following instructions assume that you've chosen `~/code` as the workspace directory. Your workspace directory can be anywhere but typically you will want to put it somewhere within your home directory for easier access.

Create the workspace directory:

	mkdir -p ~/code

Change the current working directory to the workspace directory:

	cd ~/code

From here this tutorial assume that your current working directory is `~/code`.

## Checkout Code ##

Learn more about git on its [official website](http://git-scm.com/), the [Git Community Online Book](http://git-scm.com/book), and in the [Git Internals book](https://peepcode.com/products/git-internals-pdf), which best explains how git works.

Initial clone:

	git clone https://github.com/d-ronin/dRonin/

Change current directory to ~/code/dRonin:

	cd ~/code/dRonin

From here this tutorial will assume that your current working directory is `~/code/dRonin`.

To pull the latest changes:

	git checkout next
	git pull

Display information about your current workspace:

	git status --short
	
## Installing Build/Debug tools ##

From here, the top-level makefile in the source tree provides you with short-cuts to download, build, install and configure the remainder of the tools you'll require.

The steps in this section:

* **DO NOT** require root (or sudo) permissions since they will be installing only into the `./downloads` and `./tools` directories within your workspace.
* **DO NOT** require you to change your PATH environment variable since paths are all controlled by the Makefile during the build.

Installing these tools only within your workspace (rather than for the entire system) is a design goal.  This provides two main features:

* The tools in your workspace can evolve separately from the versions required by your distribution.
* Installing tools for dRonin does not destabilize any of the other tools already installed on your PC.

### Installing the build tools ###

Install ARM tools, needed to build flight firmware:

	make arm_sdk_install

The QT tools are a required component for compiling and running the dRonin software.  The Makefile will automatically download and install the required version by running this command from the top of your workspace:

	make qt_sdk_install

This will download the large QT installer, and will run it with all of the right defaults to install it into the "tools" directory within your workspace.

**Note:** You must accept all defaults to get the right things installed in the right place, except for the installation directory - **enter the path as prompted by the install script**. You don't have to let it run QT Creator at the end.

## Installing udev rules ##

You need to grant permission for normal users (ie. not root) to access your flight-controller boards from the GCS.  This is accomplished by installing specific udev rules for the various OpenPilot and Tau Labs boards.

Check if your user is in the group "plugdev"

	groups

If you don't see plugdev as root add the group to your user (change user with your pc's username)

	usermod -a -G plugdev user

If group does not exist create it and try again the above step

	groupadd plugdev

Disconnect all flight controller boards from your PC and run these commands:

	sudo cp package/linux/deb/_package.udev /etc/udev/rules.d/45-dronin-permissions.rules
	sudo udevadm control --reload-rules

## Building dRonin ##

Build the GCS and firmware by invoking the top level makefile like this:

	make all

To run the GCS after building it:

	./build/ground/gcs/bin/drgcs

**Note:** You should never need to run the GCS as root.

## Android GCS Tools ##

**This step is only required if you plan to build the dRonin Android GCS app.**

First, we need to install a java compiler and ant build tool.  We use the default for your distribution:

	sudo apt-get install default-jdk ant

Then, install the Android Development Kit (ADK) into the "tools" directory within your workspace:

	make android_sdk_install
	make android_sdk_update

You may have to run the following command and manually install Android SDK Build-tools version 20. Other packages that appear don't need to be installed or updated.

	./tools/android-sdk-linux/tools/android update sdk

If you run the following command you should see the target "Google Inc.:Google APIs:14" listed.

	./tools/android-sdk-linux/tools/android list targets

## OpenOCD Debugger for STLink v2 ##

**This step is only required if you are a developer and you plan to develop (and debug) code for the flight controllers or modems**.  This is a tool that will allow you to attach gdb (or eclipse) to the board so that you can halt and single step the firmware running on the board.

Install the system packages required to build a new version of openocd:

	sudo apt-get build-dep openocd libtool automake aclocal libftdi-dev makeinfo texinfo

Download, build and install the openocd tools:

	make openocd_install

The openocd tools will be installed into ./tools/openocd within your dRonin work space.