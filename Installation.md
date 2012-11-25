# Windows Installation

TBD

# Linux Installation

Initial requirements:
- JRE 1.6 or above (linux distros like Linux Mint have Open JDK installed by default, this should be sufficient).
- Java wrappers:

`sudo apt-get install java-wrappers`

- SWT library. It's not bundled with Linux version of TimeCult not to create a dependency of timecult-<..>.tar.gz on 32/64 OS versions. To install SWT on GTK-3-compatible environment you may need to run the following commands:

`sudo apt-get install lib-gtk-3-jni libswt-gtk-3-java`

or for cairo library (instead of lib-gtk-3-jni):

sudo apt-get install libswt-cairo-gtk-3-jni