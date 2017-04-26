# Homelab Hardware

## Server Buying Advice
### Rack Mounted
So you are looking for a Rack Mounted enterprise server and you are wondering which one to get based on how much you want to spend, how much rack space you have, how loud it is and how much power it will use. First up a quick bit of info about HP/Dell servers and what you will want to look for and what you will want to avoid.

##### Which generation do I want?
This is the most common question regarding servers.
Avoid HP servers prior to G6 and Dell servers prior to 11G (Rx10, e.g. R610, R710 are 11G) as they will be loud and power hungry.
In addition, they will likely have older CPUs and use DDR2 memory.
They will also probably only be capable of 3Gb/s SAS/SATA interfaces and drives sized <=2TB. 

In a nutshell, you are looking to pick up anything HP G6/Dell 11G or later.
Although it may be more expensive initially, you will have a much better time in the long run with regards to noise, power bills and general headaches.

If you can get a HP Gen8/9 or Dell 12/13G server, even better.

***HP Specific Comments:***
>HP has locked down their newer servers quite tightly in terms of hardware, and G5/6/7 caddies don't fit G8/9 servers. The RAID will also run in degraded mode if you try to reuse a caddy by swapping hard drives, because the caddy is "smart" and has a memory chip in it. It can tell when you've done a swap of hard disks.

***Dell Specific Comments:***
>SFF (2.5") Dell 11G caddies don't fit in some 12G+ servers and vice versa


##### Power Consumption and Noise
**It is worth noting that rack mount hardware isn't for every homelab, especially if you are concerned with power consumption and noise.**

Although most newer servers are (mostly) quiet when idle, they can get rather loud at load.
Every individual has different tolerances for noise, so a server that someone mentions to be "quiet" might not be quiet for you.
Expect power consumption for the recommended servers to be about 100W - 140W idle (sitting at the desktop), and higher when at load.
The older servers will consume upwards from 200W idle.

### HP
##### HP Microserver
HP also have a Line of Microservers that are small 4 Bay SATA servers and work great as a first box.
Most people use them to make a home NAS (using something such as FreeNAS) or for virtualisation (although virtualisation will require slightly more than the base spec to be effective).  

As for which version of the ProLiant Microserver series you want to buy, if you are only going to run it as a NAS for your network then you can go for some of the older versions all the way back to the N40L.
But considering the price of the Gen8 ones at the moment, there is no real reason for not getting a Gen8 for your network.
At the time of writing, in the UK these can be bought for £116 after cashback deals (Update: 17/01/2017, average price is now upwards from £180, but cashback deals are stick common).

The Microservers do contain an onboard USB port which makes them ideal for using with an OS that can run from a flash memory stick (e.g.: FreeNAS) which will allow you to maximize your Disk space. 

If you need something a little bigger than the Microservers, but still don't want a Rack Mounted Device, one of the more popular "Tower" style servers from HP is the ML10.
The ML10 can be picked up from eBay for around the £250 mark and have 6x3.5" drive bays, so can do more storage than the Microservers.
In some countries they are cheaper and much more readily available than the Microservers mentioned above.

##### HP RAID Controllers
More recent HP's will come with a P410i, but it is important to find out which controller your system ships with.
Some servers ship with a BBWC (battery-backed write cache) and some will ship with a FBWC (flash-backed write cache). 

As the name implies, a BBWC uses a battery and some DRAM chips to cache information for faster performance.
A downside to this technology is that the system won't be able to flush its write cache when the battery is dead.
You need to replace the battery when it dies.

The FBWC uses an NVRAM / flash memory chip (kind of like in SSDs) to cache data, and can store data until power is restored in the event of a power failure.
The FBWC does not require a change of batteries because it does not use any.

### Dell
/u/confusingboat's regex purchasing guide to Dell hardware.
If the model of Dell server or disk shelf does not match this regex, it should generally not be considered for purchase due to its age, etc.

    ^\s*(\D\d[^0]\d{1,2}(\sII)?)|(MD?\d{4}\D?)\s*$

[Test me with Rubular!](http://rubular.com/r/eXOtJZJB65)

If you need to know the depth of a Dell server, look at the [Dell Rack Server Depth](https://www.reddit.com/r/homelab/wiki/hardware/dell/depth) wiki page.

##### Dell R710
The Dell R710 is one of the more popular servers here on /r/homelab. More info can be found on the [Dell R710](https://www.reddit.com/r/homelab/wiki/hardware/dellr710) wiki page.

##### Dell RAID Controllers
Lots of Dell servers still have Perc6/i Raid cards in them. 
These cards will not be able to use a drive over 2TB and Dell have no plans of ever updating the firmware to support the larger drives we want to use. 
If your server comes with a Perc6/i and you want to use larger drives then you will need to upgrade it to a newer card.
The 2 most popular options if you want to stay with Dell are the H200 or the H700.

Card | RAID Modes | BBWC | JBOD
---|---|---|---
H200 | 0, 10, 10 | No | Yes
H700 | 0, 1, 5, 6, 10, 50, 60 | Yes | No

Now which one to choose will depend on your needs, if you are:

* only interested in hardware RAID, the H700 is better as it supports BBWC and has more RAID options.
* going to be running FreeNAS or similar (for storage), go with the H200. This card supports JBOD (Just a Bunch of Disks) mode which is what you will want to pass SMART data through to the OS. 

If you are not using drives over 2TB is possible to use the Perc6/i, but be aware the card is only a 3Gb/s card where as the other 2 are both 6 Gb/s. 

At the time of writing the H200s are available on ebay for ~£50, and the H700s are ~£100.

##### Other Dell Hardware
Hardware you won't find on /u/confusingboat's list.

###### **Dell CS24-SC**

An unsupported model of butt servers rumoured to have been built for Facebook.
A Rambling Geek has a [detailed report](https://aramblinggeek.com/on-the-dell-cs24-sc-server) on the machines.
Often cheap, but best avoided outside of the US, where aquiring spare parts become expensive. 

###### **Rebranded / OEM Dell Hardware**

You can often find Dell hardware that has been customized by other brands.
Often these can be flashed back to stock Dell firmware and the only real difference is the front cover.

Brand| Model | Original Dell Model
---|---|----
EMC | RecoverPoint Gen4 | R610
EMC | Avamar ADS Gen3 | R710
McAfee | FW1100-F | R610
McAfee | WG5500 | R710
Google | Search Appliance GB-7007 | R710
Cisco | IronPort S370 | R710
Cisco | IronPort C370  | R710
Cisco | IronPort M670 | R710
Cisco | IronPort S670 | R710

### Supermicro
This Supermicro guide was put together by /u/HittingSmoke and I felt it deserved to be here <---DXM765:

##### Supermicro Motherboards

The first part of the model number must start with `X9`. This is the CPU generation. E5-2600v1/v2 CPUs fall under this generation.
The next letter will be either `S` or `D` for **S**ingle-CPU or **D**ual-CPU. I'm assuming in /r/homelab we all want the D ;)
The next letter must be an `A` or `R`. `R` means socket R, which is the same as LGA2011. `A` means workstation which as far as I can tell just means it includes onboard audio and video. You'll probably want to focus on the Rs for a server build.
That's it as far as requirements. A SuperMicro motherboard starting with `X9DR` supports dual E5-2600v1/v2 CPUs. The rest of the letters indicate features. Some notables letters, starting at the end of `X9DR`...

* `L` = "Low cost" models that skimp on features. This isn't going to do you much good on used boards from what I've dug up. Worth looking at but don't go seeking them out hoping for a much better deal.
* `i` or `E` = SATA controller only.
* `3` = SAS + SATA. Usually 8x SAS via 2x 8087 from what I've seen.
* `6` or `7`= SAS2 and SAS2 6GB/s respectively.
* `F` = IPMI support. A must-have for me.
* `LN4` = 4x ethernet ports. Make special note of this one because `L` and `N` can be used individually as well.
* `+` = Extra RAM support. In the case of the X9DR3, that's 24 sticks.
* `-O` and `-B` suffixes just mean retail or bulk.

The hyphen placement seems arbitrary from model to model. Most have the i/E/3/7 before the hyphen. L's have them after.
Those are the most important. Some models are more prevalent than others. `X9DR3-LN4F+` is the common one which has 8 SAS, 6 SATA, 24 DIMM slots for a maximum of 1.5TB of RAM, 4x ethernet ports, and IPMI. The `X9DR3-F` is the same thing with 16 DIMM slots and half the ethernet ports. If you punch `X9DR` into Ebay and sort by motherboards you'll get the results you're looking for. Add `3`, `7`, `i`, or `E` to start narrowing your search based on the type of storage controller you want.

##### Supermicro Chassis

| Chassis Model   | Backplane Model | Form Factor | Expander | Backplane Connector | >2TB Drives | Bandwidth | Power Supply  | Redundant | In Production |
|-----------------|-----------------|-------------|----------|---------------------|-------------|-----------|---------------|-----------|---------------|
| SC846E1-R710B   | BPN-SAS-846EL1  | 4U          | Single   | (1) SFF-8087        | No          | 3Gbps     | 710w DC       | Yes (2)   | No            |
| SC846E1-R900B   | BPN-SAS-846EL1  | 4U          | Single   | (1) SFF-8087        | No          | 3Gbps     | 900w          | Yes (2)   | No            |
| SC846E1-R1200B  | BPN-SAS-846EL1  | 4U          | Single   | (1) SFF-8087        | No          | 3Gbps     | 1200w Gold    | Yes (2)   | No            |
| SC846E2-R900B   | BPN-SAS-846EL2  | 4U          | Dual     | (2) SFF-8087        | No          | 3Gbps     | 900w          | Yes (2)   | No            | 
| SC846A-R920B    | BPN-SAS-846A    | 4U          | None     | (6) SFF-8087        | Yes         | 6Gbps     | 920w Platinum | Yes (2)   | No            |
| SC846E16-R1200B | BPN-SAS2-846EL1 | 4U          | Single   | (1) SFF-8087        | Yes         | 6Gbps     | 1200w Gold    | Yes (2)   | Yes           |
| SC846E26-R1200B | BPN-SAS2-846EL2 | 4U          | Dual     | (1) SFF-8087        | Yes         | 6Gbps     | 1200w Gold    | Yes (2)   | Yes           | 
| SC846A-R900B    | BPN-SAS-846A    | 4U          | None     | (6) SFF-8087        | Yes         | 6Gbps     | 900w          | Yes (2)   | Yes           |
| SC846A-R1200B   | BPN-SAS-846A    | 4U          | None     | (6) SFF-8087        | Yes         | 6Gbps     | 1200w Gold    | Yes (2)   | Yes           |
| SC846TQ-R900B   | BPN-SAS-846TQ   | 4U          | None     | (24) SAS2/SATAIII   | Yes         | 6Gbps     | 900w          | Yes (2)   | Yes           |
| SC846TQ-R1200B  | BPN-SAS-846TQ   | 4U          | None     | (24) SAS2/SATAIII   | Yes         | 6Gbps     | 1200w Gold    | Yes (2)   | Yes           |

**A note on the Chassis with dual expanders:** Only 1 SFF-8087 connector is required to access all 24 drives. The 2nd SFF-8087 is optional and intended for failover with a secondary HBA.

**A note on the 846E1 and 846E16:** These are the two most commonly found models on eBay. The 846E1 is SAS1 and the 846E16 is SAS2. Often the 846E16 will be listed as 846EL1 which makes the listing look like it's selling the SAS1 version. 846EL1 actually refers to the backplane part number and the sellers often get them mixed up. So pay close attention to the details and ask the seller questions if you are unsure! Shipping these things cost a fortune so you don't want to order the wrong one.


### Blade Chassis
Being that blades can be entirely different monsters with their own nuances, and I know of several users currently in the process of building them out, I felt they warranted their own section.

##### Blade basics
###### **Who?**
We're gonna give it to you straight -- blade systems are not for the faint of heart.
They are big, heavy, loud, and can consume more power than regular systems.
Why would you want to run them then?

Well for starters, you get that "cool" factor that you don't get from your average server buy/build (this is 110% subjective).
Second, the cost savings can be considerable.
Take for example the Dell R610 vs its M610 blade cousin; at the time of this writing, the R610 (decently-equipped) can easily run you between ??? - ??? and even the barebones systems are around ??? or more.
A similarly-equipped M610 will be less than ??? (barebones w/heatsinks can be regularly picked up for /ea + shipping).

> Note: Because prices aren't listed for R610 vs M610, I just looked and the M610 is generally about 25% cheaper than the R610.

###### **What's an IOM?**
IOMs (short for I/O Modules) are what give the blades their network connectivity - whether it be Ethernet, InfiniBand or Fibre Channel.
They connect through the midplane to the blades.
Think of an IOM as a regular switch, the midplane as the cable, and the mezzanine card in the blade as the NIC.

###### **Mezza-what?**
Mezzanine cards are special NIC or HCA cards that connect the blades to the midplane (and ultimately the IOM on the other side).
These essentially replace the mainstream PCIe slots in the traditional sense of rackmount servers.
Except in a couple edge cases, you **cannot** use any old PCIe card in a blade.

##### HP C7000 and C3000
The C7000 is a full sized enclosure capable of hosting 8 full height blades or 16 half height blades.
There is also a C3000, basically a half sized C7000, capable of holding 4 full height or 8 half height blades.
Both of these enclosures have a large compatibility list, and if you get hold of one of these enclosures, you can have a mix of several different blades of virtually all generations (from G1 to G9).
You could, for example, mix a few x64 class Intel blades with some Itanium blades (eg BL860c) if you feel like dipping your toes in doomed architectures for some crazy reason.
[A brief list](http://h20564.www2.hp.com/hpsc/doc/public/display?docId=mmr_kc-0100204-12) of compatible blades and combinations can be found here.
The appropriate enclosure PDFs will also confirm blade compatibility.

Keep in mind that these enclosures require firmware on their own since they are operating pretty complex power, cooling and back-plane management.
Updates may be subject to HPE's policy of putting these behind a subscription.
An example is some show stopping firmware bugs that tripped up the ESXi Hyper-Visor has been come across in Production environments.
While this realistically wont become an issue for a Homelab, enclosures are another level of maintenance and potential problems that you need to keep in mind.
If you need a basic to even higher end Homelab, these high end, power dense and very noisy enclosures probably are not for you.

##### Dell M1000e

    This section is under construction

If you have any questions regarding the M1000e just contact /u/confusingboat for now.

###### **Servers**
**11G**

Model|Height|Sockets|Socket Type|RAM Slots|RAM Type|SFF Bays|Extras|Spec Sheet
------|--------|--------|-------------|-----------|-----------|----------|--------|------------
M610|Half|2|LGA1366|12|DDR3|2||
M610x|Full|2|LGA1366|12|DDR3|2|2 full-size PCIe x16 slots)|
M710|Full|2|LGA1366|18|DDR3|4||
M710HD|Half|2|LGA1366|18|DDR3|2||

**12G**

Model|Height|Sockets|Socket Type|RAM Slots|RAM Type|SFF Bays|Extras|Spec Sheet
------|--------|--------|-------------|-----------|-----------|----------|--------|------------
M620|Half|2|LGA2011|24|DDR3|2||[Link](https://i.dell.com/sites/content/shared-content/data-sheets/en/Documents/Dell-PowerEdge-M620-Spec-Sheet.pdf)

**13G**

Model|Height|Sockets|Socket Type|RAM Slots|RAM Type|SFF Bays|Extras|Spec Sheet
------|--------|--------|-------------|-----------|-----------|----------|--------|------------
M630|Half|2|LGA2011-3|24|DDR4|2|Optional 4x 1.8" bays|[Link](https://i.dell.com/sites/doccontent/shared-content/data-sheets/en/Documents/Dell-PowerEdge-M630-Spec-Sheet.pdf)

##### **IOMs**

**Passthrough**

* Just don't buy these, they're not worth it.

**Ethernet**

* M6220 (Gigabit, 16 internal, 4 external RJ45, 2 expansion slots)
* M6348 (Gigabit, 32 internal, 16 external RJ45, 2 external CX4 stacking, 2 external SFP+)
* M8024-k (10Gb, 16 internal, 4 external RJ45, 4 external SFP+, 1 expansion slot)

**Fibre Channel**

* M4424 (4Gb/2Gb, 16 internal, 8 external SFP)
* M5424 (8Gb/4Gb/2Gb, 16 internal, 8 external SFP)

## CPUs
### Intel
##### LGA1366 (LGA1156/LGA1150)
HP G5/6/7 servers and Dell 11G servers, ship with socket LGA1366 Xeon CPUs.
An exception to this are the Dell R210/R310 which ship with LGA1156, and R210 II which ships with LGA1150.

LGA1366 take Xeon 35xx, 36xx and E5xxx series CPUs.
LGA1156 take Xeon 34xx series CPUs.
LGA1150 take Xeon E3-12xx v3/v4 series CPUs.

Xeon 5500 series are based on Nehalem architecture (45nm) and are less efficient than Xeon 5600 series Westmere architecture (32nm).
Xeon 5600 series CPUs and above come with AES-NI, which is handy for offloading encryption to the CPU.

The 3 main variants for LGA1366/LGA1156 CPUs are as follows:

* `X` Performance
* `E` Mainstream
* `L` Low Power/High Efficiency

If the server has an Exxxx series of Xeon processors, it is useful to double check its specifications on the [Intel ARK website](http://ark.intel.com).
There are a couple of versions of this CPU that have a smaller cache, only support slower RAM and most importantly DO NOT have Hyper-Threading.

##### LGA2011/LGA2011-3

These are Intel's biggest, baddest CPUs.
Normally they are in servers manufactured in the last 4-6 years.
Most newer Dells (12/13G) and HPs (G8/G9) will have these CPUs.
Also this range of CPUs is very versatile, you could quickly go from a 4-core baby to a 16-core beast by only changing your CPU.

Please note, LGA2011 and LGA2011-3 are **NOT** compatible.

LGA2011/LGA2011-3 CPUs have the naming scheme `Ex-yyyy Vz`, where `x = 3/5/7`, `y` is the product family, and `z` is the version number (for more info, visit [About Intel Processor Numbers](http://www.intel.co.uk/content/www/uk/en/processors/processor-numbers-data-center.html)).
LGA2011 is mostly compatible with Xeon `Ex-xxxx v1/v2` series CPUs, and LGA2011-3 is mostly compatible with `Ex-xxxx v3/4` series CPUs.
However, if you're not sure, always double check.

* `E3` Basic CPU (the baby of the family), most are under 8 cores and have only 1s scalability (more on that later).
* `E5` A step up from `E3`s, and where it starts to get a little more intense (the bigger brother). Most are 8+ cores up to 22 cores. Also can scale to 2s or 4s. This means that you can have 2 or 4 CPUs on your motherboard (*2s*ocket, *4s*ocket).
* `E7` The biggest brother, or "the big guns". This is the stuff you make huge Folding@Home labs with or massive video transcoding servers. Most of the E7s have 8s scalability, so you can have **8 sockets**! However, you can only get 8s if you have a top-of-the-line Supermicro server. In theory, you could have *192 CPU cores and 394 logical cores* if you had k to spend.

95% of 2011s have AES-NI, but a good place to double-check would be [Intel ARK](http://ark.intel.com) as mentioned above.

### AMD
Is it worth mentioning?

## Storage
### Drives

	Yet to be written

### DAS
Direct Attached Storage, also referred to as JBOD, is a way for you to add drive bays to your server.
They are connected to a server by an external HBA or RAID card.
Generally, you're going to want a DAS that has an SFF-8088 connector, to support 6Gb SAS/SATA. 

Name|Form Factor|SAS Version|Drive Bays|Connection|Power Usage (Empty)|Noise|Price
-|-|-|-|-|-|-|-|-
Lenovo SA120|LFF|2|12|2x SFF-8088 per controller|~40w|?|$220-400|
Dell Xyratex Compellent HB-1235|LFF|2|12|3x SFF-8088 per controller|56w with 1 PSU|60dB|~$100|
HP D2700|SFF|2|25|2x SFF-8088 per controller|41w|70db|$125-$300|

### RAID Cards
RAID cards come in a variety of flavors, some boasting more features than others, but can come at a higher cost vs ones with fewer features; however they may more appealing for its cost when compared to the higher end model(s).
LSI RAID controllers are the most popular as they offer many tools and LSI's support is quite good should you have an issue, us here at /r/homelab or /r/datahoarder can't resolve.
Some cost effective RAID cards are as followed with features as well:

* IBM M5015 (LSI based) is a 6Gb SAS RAID card supporting RAID 0,1,5,10,50 (and RAID6 and RAID 60 with an adv key) as well as a 512Mb or 1Gb cache w/ BBU
* LSI 9260 8i (LSI Based) is a 6Gb SAS RAID card supporting RAID 0,1,5,10,50, and 60 as well as a 512Mb or 1Gb cache w/ BBU; [which is supported by ESXi](http://partnerweb.vmware.com/comp_guide2/detail.php?deviceCategory=io&productid=12384)

When shopping for a RAID card that is LSI based the ending number and letter such as "8i" specifies how many drives it supports and if it is I=Internal or E=External, a 4i would support 4 internal drives.

Please also be sure that your selected OS has drives for the RAID card you have chosen, if you're using VMware please be sure to consult [VMware Compatibility Guide](http://www.vmware.com/resources/compatibility/search.php) , or Google of course. 

### HBAs
HBAs (Host Bus Adapters) are used for several things.
One of the most common is to add additional hard drives when you've run out of onboard SATA ports, or if your motherboard does not have a compatible SATA controller for the OS to recognise.
Operating systems such as FreeNAS rely on HBAs with a specific phase/version of firmware to function properly.
FreeNAS recommends a LSI 9211-8i or a M1015; both of these cards utilize the same LSI controller and would then be flashed to IT firmware.
IT firmware allows the controller operate in JBOD mode (to pass SMART and drive information onto the OS whereas a RAID controller does not).

Popular Internal HBA's are as followed:

* IBM M1015 (Rebranded LSI 9211-8i controller)
* Dell Perc H200/H310 (SAS 2008 based and compatible with LSI 9211-8i IT firmware) (see above for more info on [Dell Cards](https://www.reddit.com/r/homelab/wiki/hardware#wiki_dell_raid_controllers))
* LSI 9211-8i

Popular External HBA's are as followed:

* LSI 9200-8e
* Dell 6Gbps SAS HBA

The 9200-8e could be used for a Lenovo SA120 DAS connected to a FreeNAS VM; in this example. 

When shopping for a HBA card that is LSI based the ending number and letter such as "8i" specifies how many drives it supports and if it is I=Internal or E=External, a 4i would support 4 internal drives.

Other HBA's can also provide the same function depending on the OS of choice, it is best to do some homework on what HBA you should use for your build based around what your OS supports and recommends. 

If purchasing a HBA to pass through to a VM be sure that your hardware supports PCI device passthrough to the VM

### [Can I virtualize FreeNAS?](https://www.reddit.com/r/homelab/wiki/hardware/virtfreenas)

## APC's / Battery Backups:
For keeping your homelab alive during brief power outages or during a complete power failure, you first have to ask yourself if you have a server rack or not, then determine how many (roughly) Kw's or watts you're using.

* Tower: SUA1500 will do 980watts of backup power, and the SUA2200 will do 1980watts of backup power. Both models support network management cards to powerdown multiple servers or other equipment that can receive shutdown signals.

* Rackmount: SUA1500RM2U will do 980watts of backup power, and the SUA2200RM2U will do 1980watts of backup power. Both models support network management cards to powerdown multiple servers or other equipment that can receive shutdown signals.

## Other Resources

### [Muffin's Server Guide](https://www.reddit.com/r/homelab/wiki/hardware/muffinsguide)
### [Intel Ark](http://ark.intel.com)
### [VMware Compatibility Guide](http://www.vmware.com/resources/compatibility/search.php)
### [Physical Terminations Guide](http://packetlife.net/media/library/22/physical_terminations.pdf)