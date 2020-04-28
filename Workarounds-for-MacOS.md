**WARNING: Work in Progress!** ⚠️

Unfortunately there is some bug in Virtualbox for OSX causing the Emulator running in the Lubuntu Image to miss almost everything Mouse and Keyboard event, as you probably have noticed if you are using an Apple device.

I would like to recommend 2 alternatives to VirtualBox which should solve this Issue for you. While one approach is a paid application, the recommended tool is completely free, but does come with a few restrictions compared to the fully supported Virtualbox toolchain.

Please be aware of the fact, you should be able to use those alternatives on Windows or Linux, too. But due to the fact that only macOS users are experiencing the described problem I am only going to explain the steps required to get it running there in detail.

## VMWare Fusion

First, you will have to Download and Install the Application from ??? as usual. You will be present with the option to buy the tool or starting a 30 days free trial period.

After the installation is done, convert your VirtualBox Image to a format compatible to VMWare. To do so, Open the Menu ??? from VirtualBox with the VM (named ???) selected and choose ???OVA as output format. Save the file to an arbitrary location (you can remember).

From VMWare Fusion import the exported ??? file via ???. There might be some warnings you can ignore. Now, try to boot the VM. If there are errors, they might be gone if you try again.

After the boot process, make sure that the essential features like mouse/keyboard/internet connection do work before trying out the Emulator which should perform better now. Have fun using it!

**Tipp:** On Windows, you might look for a software called *VMWare Player* which should be completely free. Sadly it does not exist on macOS.


## QEMU (free)

 First, you have to install the QEMU virtualization software. I recommend to use the Homebrew package manager. If you have not used it before, run the following command from the Terminal application:

???

If the installation was successful, simply run ??? to install QEMU on your device. While the installation ist running (which might take  some time) you should find out where the VDI disk image of your VirtualBox image is located. You can find it out using the *Virtual Media Manager* in VirtualBox or might look for a folder called ???. Note down the full file path.

Create a directory to store your QEMU related files:

???

Convert the VDI image to a RAW image using the VirtualBox command line utilities:

???

Convert the RAW disk image to a file compatible with QEMU:

???

Create a Script inside ??? to have a shortcut to run the Image easily:

???

Please make sure to insert the File path notes before! To make the script executable, run ???. This should allow you to execute the script via a double click.

This should be it. If there are any issues, please report them f.e. by opening an issue.
