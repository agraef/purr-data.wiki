# Installation

The easiest way to get up and running is to use one of the available binary packages, see below. But it is also possible to compile Purr Data [from source](#installing-from-source) if needed.

## macOS and Windows

Mac and Windows packages are available from the Github [releases page](https://github.com/agraef/purr-data/releases).

- **Current macOS / OSX versions** (10.11 or later): Download the **OSX 10.11** package (tagged simply **osx** in the latest releases). Some releases are packaged as zip files, in that case double-clicking unzips the package, giving you an OSX disk image (.dmg) file. Double-click the dmg file and install the application into your Applications folder as usual. For older Purr Data versions, we also distribute  **OSX 10.8** packages, which, you guessed it, are intended for older OSX versions (10.8 and later). All the Mac packages are for 64 bit Intel Mac systems, we don't have any packages for Apple silicon Macs (yet).

- **Windows** (Vista, 7, 8, 10): Download the **32 bit** (i386, WIN32, or mingw32) or the **64 bit** (x86_64, WIN64, or mingw64) package. Some releases are packaged as zip files, in that case double-clicking unzips the package, giving you an installer executable. Double-click the installer and run through the installation as usual. We recommend the 64 bit package for the latest (64 bit) flavors of Windows, but the 32 bit package should also work there, as well as on legacy 32 bit Windows versions.

Note that depending on your OS you may have to go through the necessary incantations to allow the OS to install and run an unsigned application. On **macOS**, when running the application for the first time, launch the program by right-clicking it in the Application folder, choosing "Open", and then confirm that you want to run the application. On **Windows**, you have to confirm that you want the installer to modify your system.

## Linux

The Johannes Gutenberg University (JGU) at Mainz/Germany maintains a collection of packages hosted on SuSE's [Open Build Service](https://build.opensuse.org/) (OBS). For want of a catchier name, these are also called the **JGU repositories**. You can find them in the [purr-data-jgu](https://build.opensuse.org/project/show/home:aggraef:purr-data-jgu) project.

### Installing From the JGU Repositories

**TL;DR:** Go to the [OBS Download](https://software.opensuse.org/download/package?package=purr-data&project=home%3Aaggraef%3Apurr-data-jgu), pick your Linux system, and follow the instructions.

OBS maintains package collections for different distributions in different package repositories. The precise set of distributions and their versions keep changing over time. You can find the full list by clicking on the OBS Download link above. At the time of this writing, we have repositories for Arch Linux, the most recent Debian and Ubuntu releases, Raspbian which is the Debian derivative running on the Raspberry Pi, and all recent Fedora releases.

Each repository has its own URL from which you can either download packages and install them manually, or add the repository to your distribution's package manager as explained below. You can find them by clicking on the links above (pick your system and version).

Here are a few examples for your perusal, but make sure that you check the download instructions on the OBS Download page itself for details and more current information.

#### Arch

The quick and dirty way is to edit /etc/pacman.conf and add the following:

~~~
[home_aggraef_purr-data-jgu_Arch]
SigLevel = Never
Server = https://download.opensuse.org/repositories/home:/aggraef:/purr-data-jgu/Arch/$arch
~~~

Then just run:

~~~
pacman -Sy
pacman -S purr-data
~~~

All of this needs to be done as root, using either `sudo` or `su`.

This is a simplified procedure, bypassing pacman's GPG checks. On the OBS Download page, you'll find the full instructions which also include the necessary preparations to install the GPG key of the repository needed to verify the package source. In this case remove the `SigLevel = Never` line in pacman.conf.

#### Debian

Add the repository to your apt sources and import the repository key (this only needs to be done once):

~~~
echo 'deb http://download.opensuse.org/repositories/home:/aggraef:/purr-data-jgu/Debian_11/ /' | sudo tee /etc/apt/sources.list.d/home:aggraef:purr-data-jgu.list
curl -fsSL https://download.opensuse.org/repositories/home:aggraef:purr-data-jgu/Debian_11/Release.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/home_aggraef_purr-data-jgu.gpg > /dev/null
~~~

Use "Debian_10" instead if you're still running Debian Buster rather than Bullseye; likewise if you're running Unstable or Testing. The same commands work for Raspbian and Ubuntu, using "Raspbian" or "xUbuntu" and the appropriate version numbers in lieu of "Debian_11".

**NOTE:** This creates the source in a separate file /etc/apt/sources.list.d/home:aggraef:purr-data-jgu.list. You can just remove this file when you don't need the repository any more.

Finally, sync the repository data and install the package:

~~~
sudo apt update
sudo apt install purr-data
~~~

#### Fedora

Using dnf, add the repository as follows (this only needs to be done once):

~~~
sudo dnf config-manager --add-repo https://download.opensuse.org/repositories/home:aggraef:purr-data-jgu/Fedora_36/home:aggraef:purr-data-jgu.repo
~~~

Use "Fedora_35" instead if you're still running that version; likewise for Rawhide (the current development version of Fedora).

Install the package with:

~~~
sudo dnf install purr-data
~~~

## Installing From Source

**NOTE:** Purr Data is a complicated package with many parts and many dependencies. Depending on the operating system that you use, getting all the dependencies installed can be a laborious process, and the compilation itself can take quite a while, even on modern hardware. That said, compiling Purr Data is a lot less scary than it used to be.

To build Purr Data from source, you'll have to clone the [git repository](https://github.com/agraef/purr-data) as follows:

    git clone https://github.com/agraef/purr-data

Or, if you prefer to build straight from Wilke's upstream repository:

    git clone https://git.purrdata.net/jwilkes/purr-data.git

Make sure that you have all the requisite dependencies installed ([Linux](https://github.com/agraef/purr-data/blob/master/README.md#linux), [Mac](https://github.com/agraef/purr-data/blob/master/README.md#osx-64-bit-using-homebrew), [Windows](https://github.com/agraef/purr-data/blob/master/README.md#windows-32-bit-using-msys2)), then run `make` in the toplevel source directory:

    make

On Debian/Ubuntu, Mac and Windows this should leave the ready-made package in the toplevel source directory. Install this as usual. On other Linux systems you can run the following command instead (this also works on Debian/Ubuntu, if you prefer this method or if you don't have the Debian packaging tools installed):

    sudo make install

After a `make install`, you can uninstall the software again as follows:

    sudo make uninstall

Afterwards, to clean the source directory:

    make realclean

Note that this puts the source into pristine state again, like after a fresh checkout, so that you can run `make` from a clean slate again. Also, all build artifacts will be gone, and hence you won't be able to run `make install` or `make uninstall` any more. So you want to do this only *after* you've finished the installation process.

### Purr Data "Light"

There are some ways to speed up the build, please check the Makefile for details. In particular, try running:

    make light

This will build a minimal, no-frills, vanilla-like Purr Data system with just the essential externals included. This build finishes *much* faster. It will also lack the everything-and-the-kitchen-sink collection of externals which a Purr Data installation normally includes. But vanilla Pd users might actually prefer it that way.

### Using MacPorts

When compiling on the Mac, the [build instructions](https://github.com/agraef/purr-data/blob/master/README.md#osx-64-bit-using-homebrew) tell you to install dependencies from [Homebrew](https://brew.sh/). If you have Homebrew on your Mac already, that's fine, but if you're using [MacPorts](https://www.macports.org/) instead, then you can also just install the dependencies from there. This requires a few [changes](https://bitbucket.org/agraef/purr-data/commits/macports-build) in the embed-MacOSX-dependencies.sh script, however. If you go that route, you can just use my [macports-build](https://bitbucket.org/agraef/purr-data/branch/macports-build) branch on Bitbucket in lieu of the main repository. You can grab that branch as follows:

~~~
git clone --branch=macports-build https://agraef@bitbucket.org/agraef/purr-data.git
~~~

Then make sure that you have the requisite [Mac dependencies](https://github.com/agraef/purr-data/blob/master/README.md#osx-64-bit-using-homebrew) installed from MacPorts and compile as explained above.

## Running Purr Data

Having installed Purr Data, it's time to kick the tires. You can learn more about Purr Data and how to use it in our [Meet The Cat][] tutorial. Or just run the application and launch the help browser (Ctrl+B on Linux and Windows, Cmd+B on the Mac, or choose "Help Browser" from the Help menu) to discover things and have fun!

Purr Data should provide you with some icon (named "Purr Data" or "Pd-l2ork") to launch the program, either in the start menu (Linux, Windows), or in the Launchpad and the Applications folder (Mac). On Linux, it's also possible to run the application from the command line, by executing the `purr-data` program (if you're using the JGU packages), or `pd-l2ork` (if you've installed Purr Data from source or a non-JGU package).

### First-Time Setup

You will probably want to set up your audio and MIDI devices first. This is done in the Preferences dialog (Ctrl+P on Linux and Windows, Cmd+, on the Mac, or choose "Preferences" from the Edit or application menu). The first "Audio" tab has the audio settings, the second "MIDI" tab, you guessed it, lets you configure the MIDI settings.

### macOS and Windows Users

Configure your audio and MIDI inputs and outputs by choosing the devices from the dropdown lists in the dialog. Note that you can configure multiple inputs and outputs (up to four different devices on the "Audio", and up to ten different devices on the "MIDI" tab).

![Audio and MIDI setup.](prefs-audio+midi.png)

### Linux Users

In Linux the audio and MIDI interface is a bit different. First, on the **Audio** tab you select which kind of audio interface you want to use, ALSA or JACK. [Jack][] is often used because it offers the possibility to route audio signals between different Jack-enabled applications, and in Pd it sometimes works better with lowly onboard sound cards. If you choose this option, you only configure the number of Jack inputs and outputs that you want. Routing the audio is then done through a Jack control application such as [QjackCtl][], which should be readily available on most Linux distributions.

![Linux Jack setup.](screenie-linux-jack.png)

You can also use the native ALSA audio interface, if your sound card works fine with it and you don't need Jack's routing capabilities. In this case you can choose your input and output devices from the dropdown lists like on Mac and Windows.

![Linux ALSA setup.](screenie-linux-alsa.png)

Finally, on the **MIDI** tab leave the default ALSA option enabled, and choose the number of MIDI input and output ports that you want (0 is the default). You then still have to use a tool like [QjackCtl][] to route MIDI data from and to the "Pure Data" ALSA MIDI ports.

![Linux MIDI setup.](screenie-linux-midi.png)

### Using Jack MIDI with Purr Data

Note that there is no built-in Jack MIDI support in Purr Data right now. However, it is possible to route data from and to Jack MIDI ports by using an **ALSA-Jack MIDI bridge**. Here's how to set that up. In QjackCtl's setup, make sure that you have selected `seq` as the MIDI driver. This exposes the ALSA sequencer ports of Purr Data (as well as any other non-Jack ALSA MIDI applications) as Jack MIDI ports, so that they can easily be connected to your Jack MIDI applications. As an alternative, you can also run [a2jmidid][] as a separate ALSA-Jack MIDI bridge. The latter method works well with both Jack1 and Jack2. Jack's built-in bridge also does the job in Jack1, but in Jack2 it doesn't list the ALSA ports by their name, so it's better to use a2jmidid in that case. When in doubt, just use a2jmidid. You can have QjackCtl autostart a2jmidid by placing the command `a2jmidid -e &` into the "Execute script after Startup" field which can be found under "Options" in QJackctl's Setup dialog. (Don't forget the trailing `&` character, otherwise QjackCtl will hang at startup!)

![Linux Jack MIDI setup.](screenie-a2jmidid.png)

**NOTE:** None of the above seems necessary on systems running [Pipewire](https://pipewire.org/) with the pipewire-jack module, which completely replaces Jack1 and Jack2, and Pipewire will have the ALSA-Jack MIDI bridge automatically enabled. (At least that's the case on my system, YMMV.)

## Submit Your Feedback

That's all for now, folks. Any questions, suggestions or comments? Just drop us an email on the [DISIS Pd-l2ork mailing list](http://disis.music.vt.edu/listinfo/l2ork-dev), file an [issue](https://github.com/agraef/purr-data/issues), or drop us a [pull request](https://github.com/agraef/purr-data/pulls)!

Albert Gräf <aggraef@gmail.com>

[Meet The Cat]: https://agraef.github.io/purr-data-intro
[Jack]: http://jackaudio.org/
[a2jmidid]: http://repo.or.cz/a2jmidid.git
[QjackCtl]: https://qjackctl.sourceforge.io/
