# Tutorials and How-To's

This is a work-in-progress for now, take what you see here with a grain of salt.



### ~~Picking a hypervisor~~
~~These days there are 4 main hypervisors you can use, there are more out there but these are the main ones:~~

~~- [VMware vSphere/ESXi](https://www.vmware.com/products/vsphere-hypervisor.html)
- [Proxmox](http://proxmox.com)
- [Citrix XenServer](https://www.citrix.com/products/xenserver/)
- [Microsoft Hyper-V](https://www.microsoft.com/en-us/cloud-platform/virtualization)~~

~~[this section needs a bit of fixing, not sure if it shoud go here]
There are a few key differences with all of these. Namely Proxmox is essentially Debian Jessie with some extra software on it (very free and open-source). Along with classic QEMU virtualization, Proxmox also utilizes LXC, which is a sort of Linux virtual machine. It uses some base files and kernel from the host OS while using other files (ex, your Samba config) inside that container. ESXi uses a modified Linux kernel for booting, and uses RedHat for serving up most of the user space. XenServer uses modified CentOS base and Xen hypervisor for its platform. Finally Windows Hyper-V is proprietary to Windows and sits on top of their Windows Server OS. It can only be used in Windows Server Standard and Datacenter~~

^ Why is this here?

OP of that blurb there. Don't quite know why I put it there. Must have been too many late nights...


## Unlocking a R720XD Google T4 appliance

If you're considering an R710, an R720XD would likely be a better choice. 

If you've acquired one of these it's easy to reset the bios password and make it a standard R720XD.


**Resetting the BIOS password**


Download the ISO from this link: https://dell.app.box.com/v/BootableR720XD And make it bootable with Rufus. 

Boot the server off the usb (should do it automatically) And let the updates finish.

The BIOS should be updated to the newest version, along with the firmware for all other system components. There's a jumper near the PSU/behind the CPU's. Set it to reset the password (since you ran the update disc the BIOS will recognize the jumpers)

http://i.imgur.com/WpRzszb.png

Don't forget to move the jumpers back to where they were after the password has been cleared.

Now you're done. Throw in the drives and create a new array! 


**(Optional) Removing the Google Branding.**


After following this process, the system will be identified as a Dell R720XD DBE. The Dell boot logo will be restored, along with the iDRAC and software update logos within your OS. 

Another benefit of removing the Google branding is that the DRAC licensing option will be restored, allowing you to apply an iDRAC enterprise key. 

Please note that this change is not currently reversible. There are no known drawbacks to following this procedure.

- Boot the server, and enter the setup menu (press F2 when prompted)
- Select 'iDRAC Settings' and then 'Network'
- Choose one of the onboard NICs to use for iDRAC communication (LOM1-4) and attach it to your network. Enter IP address information further down the page. You won't be able to use the dedicated NIC until an enterprise license has been activated.
- Go back to the previous page and choose 'User Configuration'
- Remove the default Google iDrac username and password and set your own.
- Press 'Finish' to apply your settings. You may need to reboot the server for the changes to take effect.

- Download the compressed Identity module here - [http://www.dell.com/support/home/us/en/04/Drivers/DriversDetails?driverId=YVMN5]
- Extract the Identity module.
- Browse to http://ip-address-of-the-iDRAC and enter the credentials that you specified above.
- In the left-hand menu, expand the option 'iDRAC Settings' and choose 'Update and Rollback'
- Choose the extracted Identity module and then 'Upload'
- Under the 'Update Details' section, select your .pm file and 'Install'
- In the left-hand menu, expand the option 'Server' and choose 'Job Queue'
- Once the job has completed, reboot the server. The system will come up with the branding again but a message will pop up stating that the branding is being modified. Once complete, your server will reboot and the branding will have gone. You may need to remove power to the server so that the iDRAC can reset properly.

- You can now apply an iDRAC7 enterprise key. These can be purchased from eBay or from a Dell partner. To apply a 30 day trial, download and boot from the following ISO: http://www.dell.com/support/home/us/en/04/Drivers/DriversDetails?driverId=3NHMY
- You can pop off the cover for the dedicated NIC and configure the iDRAC to use it instead of one of the LOM ports.



## UPS AUTO SHUTDOWN

### SAFETY FIRST

**Human Safety**

**NEVER PULL A POWERED UPS POWER CABLE FROM THE MAINS**

The UPS must **always maintain proper earth grounding** during simulated power outage tests. Use the switch on a power strip in-line between the UPS and the Mains to simulate a power outage. This will keep the ground wire connected at all times. Do not connect your servers to this power strip as it will be turned on and off repeatedly to simulate power outages. 

[Grounding Requirements for APC Products](http://www.apc.com/us/en/faqs/index?page=content&id=FA157422)

**Data Safety**

Connect all servers (or one power supply on dual equipped servers) directly to the Mains. Use a different power strip from the one powering the UPS. The server should **not** be powered by the UPS during the initial software setup. This will reduce the risk of accidental data loss resulting from a hard shutdown as some settings can instruct the UPS to turn off abruptly. 

**Simulated Power Outage**

Use the power switch on the power strip inline to the UPS to simulate an outage. Flip the switch and monitor the logs. (e.g. tail -f /var/log/apcupsd.events) The server should begin to notice the loss of power in 30-60 seconds. Make adjustments to your configuration and repeat the tests. Once the shutdown software testing is stable, move the server power cables back to the UPS for final load testing. Adjust the shutdown percentages or shutdown times as needed.

### QNAP

    System Settings -> External Device -> UPS

**USB**

A USB cable is auto detected. QNAP shows battery percentage on the web GUI page (System Settings / External Device / UPS). Set to "Turn off the server AC after power fails". Tested with an APC Back-Ups RS 700G with included RJ45->USB cable. 

    # Settings to check in GUI
    USB Connection
    Turn off the server after the AC power fails for minutes: 1

**Network**

IP address of the APC AP9617 network card required. Uses SNMP protocol. Battery runtime populated automatically. Tested with SMART-UPS 1400 & AP9617 card. 

    # Settings to check in GUI
    SNMP Connection
    IP Address: 10.0.0.5
    Turn off the server after the AC power fails for minutes: 1

**Notes**

QNAP took 3+ minutes to shutdown. An event entry was created. A single beep noted the shutdown, but nothing was visible on the QNAP LCD during shutdown. 

[QNAP Docs](http://docs.qnap.com/nas/4.0/en/index.html?ups.htm)

### Proxmox

Install apcupsd

    apt install apcupsd

Edit the settings in /etc/apcupsd/apcupsd.conf as appropriate for your cable type. 

    nano /etc/apcupsd/apcupsd.conf

**Serial**

    UPSCABLE smart      # gray apc smart cable
    UPSCABLE 940-0095A  # or use the cable part number
    UPSTYPE apcsmart
    DEVICE /dev/ttyS1

**Network**

Set DEVICE ip:apc:passphase where passphrase is the Authentication Phrase set from the AP9617 internal web gui System / User Manager (older firmware). Configuration / Shutdown (newer v6.4.0 firmware)


    UPSCABLE ether
    UPSTYPE pcnet
    DEVICE 10.0.0.5:apc:apc1234567890apc     

**USB**

    UPSCABLE usb
    UPSTYPE usb
    #DEVICE #device is not needed. UPS is auto detected. 

**Common Settings**

    UPSNAME officeups1  #arbitrary UPS name
    BATTERYLEVEL 50     #Shutdown at 50% power remaining
    MINUTES 5           #Shutdown at 5 minutes power remaining
    TIMEOUT 60          #Shutdown when on battery for 60 seconds - 0 to disable and use percentage

**Final Setting**

Then set in /etc/default/apcupsd

    ISCONFIGURED=yes

Reboot or run 

    /etc/init.d/apcupd start 

**Troubleshooting**

Forgetting to set ISCONFIGURED will result in apcupsd acting like it is not working at all. 
    
    service apcupsd restart           # Restart the service
    tail -f /var/log/apcupsd.events   # Check the logs
    apcaccess                         # Show current apcupsd status


### VMWare

**Prerequisites**

  * APC 9617 Network Card with a fixed IP
  * All virtual machines must have VMWare Tools installed
  * APC VMWare Appliance with a fixed IP. PowerChute Network Shutdown v4.1 VMWare Virtual Appliance ([Download PCNS v4.1](http://www.apc.com/tools/download/download.cfm?sw_sku=SFPCNS41-V&software_id=AKRN-9ZPCT8&family=&part_num=SFPCNS41-V&swfam=&tsk=&swtyp=)) 

**Network Card**

Setup a fixed ip address and email notifications. A black APC serial cable may be needed to configure the card. The default apc/apc username and password will work, but an Authentication Phrase must be setup in System / User Manager (older firmware) or Configuration / Shutdown (newer v6.4.0 firmware). I used 'apc1234567890apc', it will be needed in the VM setup. Firewall might need UDP 3052 & TCP 3052, 6547, & 80 opened, but was not needed on a stock ESXi 6.0.0 test. 

**Appliance VM**

Install the OVA appliance file using the vSphere Client desktop application. File -> Deploy OVF Template. Once uploaded, start the VM in the Console and configure basic network settings. Reboot for final configuration via web browser. Open https://ipaddress:6547 to access the PCNS web page. Select 'Configure Events'. Enable shutdown in the 'UPS on Battery', 'Runtime remaining below threshold', and 'Battery Discharged shutdown' settings.  

**vSphere settings**

Set the APC Appliance to be first in the Configuration tab -> Virtual Machine Startup/Shutdown -> Properties -> Startup Order as that will make it last to shutdown. Set the Shutdown Action to Guest Shutdown. Make sure all VMs have the VMWare Client Tools installed. Check the Summary tab of each virtual machine to verify.  

[How to: Shutdown ESXi host in case of a power failure](https://www.vmguru.com/2013/06/how-to-shutdown-esxi-host-in-case-of-a-power-failure/)

[How to: Shutdown Synology DSM 6.0 from APC](https://www.reddit.com/r/homelab/comments/4ry5n8/powerchuteesxisynology/)

### FreeNAS

**USB**

Back-Ups RS700 (BR700G) USB

    Services -> Wrench icon
    Driver: 'APC UPS 2 Back-UPS RS USB USB (usbhid-ups)'

Search for the USB port

    [root@freenas] ~# grep usb /var/log/messages
    Dec 30 20:14:11 freenas ugen1.6: <American Power Conversion> at usbus1
    Dec 30 20:15:53 freenas notifier: Connected to UPS [ups]: usbhid-ups-ups

    Port: /dev/ugen1.6   #as found in the search.

The remaining setting can be left at their defaults. User: upsmon Password: fixmepass work fine. Enable Email updates and enter an address. 

**To monitor the UPS**

A working battery looks like this.

    [root@freenas] ~# tail -f /var/log/ups.log
    20151230 205553 100 121.0 0 [OL] NA NA
    20151230 210053 100 121.0 0 [OL] NA NA
    20151230 210553 100 122.0 0 [OL] NA NA

**Serial**

APC SMART-UPS 1400 using Gray APC 940-0095A Smart Signaling UPS Cable, driver 'APC ups 1 Back-UPS 940-0095A/C cables (genericups upstype=1)' and port '/dev/cuau0'. 

    [root@freenas] ~# tail -f /var/log/ups.log
    20151230 223820 NA NA NA [OL] NA NA
    20151230 224320 NA NA NA [OL] NA NA

Note the lack of voltage values, but the Online code OL is present. 

    [root@freenas] ~# grep uart /var/log/messages
    Dec 30 16:43:09 freenas uart1: <16550 or compatible> port 0x2f8-0x2ff irq 3 on acpi0
    Dec 30 16:43:09 freenas uart0: <16550 or compatible> port 0x3f8-0x3ff irq 4 flags 0x10 on acpi0

Black APC 940-0024C Smart Signaling UPS cable does not appear to be supported. They appear to be more like null modem cables for use in configuring the network interfaces on AP9617 cards. 

**Network**

    Driver: APC PDU3 (various) SNMP monitoring card (SNMP-UPS)
    Port: 10.0.0.5 (ip address of APC 9617 card)
    Auxiliary parameters (ups.conf):
    mibs=apcc
    community=public

### Drobo Pro

iSCSI connected Drobo Pro to server on a UPS. After your server shuts down, your Drobo device will go into standby mode (orange or yellow power indicator). When your computer shuts down, any data in transit to the Drobo device will be safely transferred to the disks. Your data is safe.

### Downloads

[APC Serial cable Wiring diagrams](http://lists.alioth.debian.org/pipermail/nut-upsuser/2005-August/000118.html)

## Installing NextCloud on Ubuntu 16.04 with Apache2, LetsEncrypt, Redis, and APCU.

[Link to tutorial](https://vroomtech.io/2016/09/15/installing-nextcloud-on-ubuntu-16-04-lts-with-apache2-lets-encrypt-redis-and-apcu/)

## Setting up Nginx reverse proxy with Let's Encrypt certificates.
[Link to part 1](https://blog.dikshant.me/part-i-nginx-reverse-proxies/)

[Link to part 2](https://blog.dikshant.me/part-ii-adding-tls-encryption-to-nginx-reverse-proxies/)

## Installing Guacamole 0.9.9 on Ubuntu 16.04 LTS with MySQL Authentication
[Link to Tutorial and Script](http://chasewright.com/guacamole-with-mysql-on-ubuntu/)