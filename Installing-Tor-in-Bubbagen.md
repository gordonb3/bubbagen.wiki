One of the packages you may find missing in the Live-USB is Tor. The reason for this is that Tor depends on cryptographic routines that may not freely be distributed. You are however allowed to install these for your own use. To prepare your system to allow Tor to be installed you need to edit the file `/etc/portage/make.conf`. Find the line where it says:
_USE="bindist"_
Change this to:
_USE="-bindist"_

Next install Tor by using the command:
_emerge --ask --verbose tor_
Note that in the list of packages that are about to be installed it will show a rebuild of openssl and openssh and their USE flags will show `-bindist` in bold green. Accept and go grab a cup of coffee as this will take a while building on the B3 itself.