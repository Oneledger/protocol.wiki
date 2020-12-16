## Setup
If you are running Mac OS or Windows then you need to set up a virtual machine before installing the app. Please check the [VirtualBox](#virtualbox) section for instructions. If you are running a Linux OS then you can proceed to [Install App](#install-app).

## Virtualbox
1. Download and install Virtualbox: https://www.virtualbox.org/wiki/Downloads
2. Download Latest Ubuntu image from here: https://ubuntu.com/download/desktop and install
3. Enable USB connection from host machine to your Ubuntu guest
  - Stop your virtual machine
  - Open Ubuntu Virtual machine settings. Go to the USB section and on the right side you will see an icon to add new filter. Click on that and you should be able to see your Ledger Nano s device listed. Select that device to add the new filter. 
  - Start your virtual machine, once started check the "Devices" menu at the top of the virtualbox window. Scroll down to USB and select your Ledger Nano S in order to mount the device to your virtual machine.
4. Run the lsusb command in a terminal to see if your device is visible:
<pre><code>$ lsusb
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
Bus 002 Device 003: ID 2c97:1011 Ledger Nano S
Bus 002 Device 002: ID 80ee:0021 VirtualBox USB Tablet
Bus 002 Device 001: ID 1d6b:0001 Linux Foundation 1.1 root hub</code></pre> 

Note: If you are having issues connecting your USB from the host to guest, try installing the virtualbox extension pack: https://www.nakivo.com/blog/how-to-install-virtualbox-extension-pack/

## Install App
1. Download Oneledger package
[olbolos.tar.gz](https://www.oneledger.io/hubfs/Website/BOLOs%20(Ledger%20App)/olbolos.tar.gz)
2. Create a folder to extract the archive to <pre><code>$ mkdir ~/bolos</code></pre>
3. Unzip package into the folder you created:<pre><code>$ gzip -d olbolos.tar.gz
$ tar -xvf olbolos.tar -C ~/bolos</code></pre>
4. Run load script to install dependencies and load app onto the ledger nano(s) device <pre><code>$ ./load</code></pre> 


