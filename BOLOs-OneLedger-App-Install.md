The following contains instructions on how to install the OneLedger app onto a Ledger Nano S device. 
(WARNING: The ledger app you will be using is not released by the manufacturer. Please use at your own risk and keep your private key data or digital assets safe.)
## Setup
If you are running Mac OS or Windows then you need to set up a virtual machine before installing the app. Please check the [Install with Virtualbox](#install-with-virtualbox) section for instructions. If you are running a Linux OS then you can proceed to [Install From Linux](#install-from-linux).

## Install with Virtualbox
1. Download and install Virtualbox along with the extension pack: https://www.virtualbox.org/wiki/Downloads
2. Download Installer Image from here: <a href="https://drive.google.com/file/d/1FUqztE9ntqYHifLgb1NZdNLB4l2FWR1p/view?usp=sharing">BOLOs-Installer</a> _md5 hash - 6f2a211e9636bfa255babbbc29c4eae9_

IMPORTANT*** Please verify the md5 hash of the downloaded file. This will ensure you've downloaded the correct file.
 <pre><code>(Windows) CertUtil -hashfile [path to file] MD5
(macOS) md5 [path to file]</code></pre>
3. Import image through Virtualbox - File -> Import appliance
![Import1](https://f.hubspotusercontent40.net/hubfs/5671690/Ledger/ledger1.png)
![Import2](https://f.hubspotusercontent40.net/hubfs/5671690/Ledger/ledger3.png)
4. Once imported, start the machine and login:
<pre><code>user: bolos
password: bolos
</code></pre>
5. Enable USB connection from host machine to your Ubuntu guest
  - Plug in your Nano S device and unlock it
  - Open BOLOs-Installer Virtual machine settings. Go to the USB section and on the right side you will see an icon to add new filter. Click on that and you should be able to see your Ledger Nano s device listed. Select that device to add the new filter. 
  - (Windows) Check the "Devices" menu at the top of the virtualbox window. Scroll down to USB and select your Ledger Nano S in order to mount the device to your virtual machine.
![login2](https://f.hubspotusercontent40.net/hubfs/5671690/Ledger/ledger4.png)
![login1](https://f.hubspotusercontent40.net/hubfs/5671690/Ledger/ledger5.png)
6. Run the lsusb command in a terminal to see if your device is visible:
<pre><code>$ lsusb
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
Bus 002 Device 003: ID 2c97:1011 Ledger Nano S
Bus 002 Device 002: ID 80ee:0021 VirtualBox USB Tablet
Bus 002 Device 001: ID 1d6b:0001 Linux Foundation 1.1 root hub</code></pre> 
7. Run the command below (You may need to re-enter the password from above: "bolos")
<pre><code>$ ./load.sh</code></pre>

8. Follow instructions displayed on your device

**(WARNING: Your device will display a message indicating that the app is not genuine. This is because the app was sent to Ledger but they have not indicated whether it was verified. It is not officially released from them)**
![install1](https://f.hubspotusercontent40.net/hubfs/5671690/Ledger/IMG_20210212_110345136.jpg)
![install2](https://f.hubspotusercontent40.net/hubfs/5671690/Ledger/IMG_20210212_110439585.jpg)
![instal3](https://f.hubspotusercontent40.net/hubfs/5671690/Ledger/IMG_20210212_110519020.jpg)

9. Once you have completed the installation you will be able to connect to OneWallet. 
 - Open OneWallet chrome extension
 - Open the "Hardware Wallet" on the left pane under Administration
 - Make sure your Ledger Nano S is connected and unlocked then click on the "connect" button
 - You should be able to access Accounts from your device now

## Install From Linux
1. Download Oneledger package and verify:
[olbolos.tar.gz](https://www.oneledger.io/hubfs/Website/BOLOs%20(Ledger%20App)/olbolos.tar.gz) <pre><code>$ md5sum olbolos.tar.gz
201c61076d83e6f94da8fa13ca67956f  olbolos.tar.gz
</code></pre>
2. Create a folder to extract the archive to <pre><code>$ mkdir ~/bolos</code></pre>
3. Unzip package into the folder you created:<pre><code>$ gzip -d olbolos.tar.gz
$ tar -xvf olbolos.tar -C ~/bolos</code></pre>
4. Run load script to install dependencies and load app onto the ledger nano(s) device <pre><code>$ ./load.sh</code></pre>
5. Follow instructions displayed on your device


