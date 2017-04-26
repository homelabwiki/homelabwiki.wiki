Networking buying guide, tips and tricks.

## For Beginners
information compiled from: https://www.reddit.com/r/homelab/comments/50llv5/best_beginnerfriendly_switches_will_update_wiki/

To determine what the best switch for you, you need to determine what your requirements are - what kinds of things you want to do with it, how important noise and power consumption is, port speeds, port types, and number of ports. 

The majority of enterprise installations use Cisco switches, so if you want to learn enterprise networking, It's worth considering buying a Cisco switch. The Cisco 3750G is often recommended; which has fans and will pull up to 100 watts (more on PoE versions), has up to 48 ports, and can do "Layer 3 Routing". However, it has no web GUI, so you'll really have to learn Cisco CLI. Note that the Cisco 3750E model has 10GbE, is stackable, and is cheaper, *but* has "univeral licensing", which means you can't get new features without a subscription. (Note that the default "IP Base" feature set likely will handle anything a homelabber would want it to do.) To get around this constraint, you *can* by versions of the 3750E that are running a more full-featured software set.  The key is a model number that ends with -E at the end, for example WS-3750-24PD-E.

Expect enterprise grade switches to pull 75-100 watts at idle. There are a few lower-power, fanless options. In particular, consider the HP 1810-24G, which is a 24 port, fanless, VLAN-supporting switch with a web interface. 

## Network Switches


Reserved for network switch info

## Gigabit Info

Avaya [ERS3500](http://www.avaya.com/en/product/ethernet-routing-switch-3500-series/). The baby of the larger Avaya switches. Early versions were re-branded Nortel switches. Interface is maddening (using Chrome pisses it off), but the switches are good options for POE (Power Over Ethernet) devices. Upgrade process requires serial connectivity, and an active Avaya service contract. 

Common Switch Models|Main Ports|Uplink Ports|Modules|Config|Stack|VLANs|PoE|Routing|Watts|Notes
:--|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:--
Avaya/Nortel 5510 | 24-48G | 2G SFP | No | Both `GUI | Yes | Yes | No | Yes | *NEED* | Worse power usage than 5520
Avaya/Nortel 5520 | 24-48G | 4G SFP | No | Both `GUI | Yes | Yes | PoE | Yes | *NEED* | Better power usage than 5510 with PoE Disabled on unused ports
Avaya/Nortel 5650TD / TD-PWR | 48G | 2XG XFP | No | Both `GUI | Yes see 1 | Yes | Non & PoE | Static, OSPF | *NEED* | Higher-end backplane and stacking throughput than 55xx series
Cisco 3560G | 24-48G | 2-4G SFP | No | CLI | No | Yes | Some PoE | Static, Dynamic | *NEED* | Cheapest, oldest, cisco Gigabit+L3
Cisco 3750G | 24-48G | 2-4G SFP | No | CLI | Yes | Yes | Some PoE | Static, Dynamic | *NEED* | Slightly more $$ b/c of stacking
Cisco 3560-E | 24/48G | 2 X2 10Gb (convertible to 2x1G SFP) | No | CLI | No | Yes | Some PoE | Static, Dynamic | *NEED* | Slightly newer than 3560G, with 10Gig support
Cisco 3750-E | 24/48G | 2 X2 10Gb (convertible to 2x1G SFP) | No | CLI | Yes | Yes | Some PoE | Static, Dynamic | *NEED* | More $$$ because stacking; otherwise same as 3560-E


` indicates preferred.

## 10 Gigabit Info

Reserved for 10Gb general info

### 10GbE (Ethernet)

Reserved for 10GbE info

### 10Gb Fiber

This will cover all things 10Gb fiber related, first we have to understand SFP vs SFP+ and the different cards that can be purchased.

##### **What's an SFP vs SFP+?**

SFP, or Small Form-Factor Pluggable, supports data rates up to 2.5Gbps, but is typically used for 1Gb uplink connections between switches.

SFP+ is an enhanced version of SFP which supports data rates up to 16Gbps, but is typically used for 10Gbps uplinks on newer switches, and for server NIC cards which support SFP+ modules.


##### **LR vs SR, what the hell is that?**

SFP and SFP+ come in two common standards, one is LR - Long Range ; and SR - Short Range. There are others but they are generally for long-haul (think cross-continent) fiber backbones.

SR Lengths 

| Fibre type(micrometers) | Range (m) |
|-------------------------|-----------|
| OM1 (62.5)              | 33        |
| OM2 (50)                | 82        |
| OM3                     | 300       |

LR Supports up to 40Km; more if signal boosters are used. They do not do as well over short (sub-5 meter) links and will sometimes fail to link up in those cases.

The most common SFP/SFP+ are SR models unless you specifically look for the LR equivalent. 

SR (Short Range) SFP/SFP+ typically utilize MultiMode Fiber which is cheaper per meter.

LR (Long Range) SFP/SFP+ typically utilize SingleMode Fiber which allows for far greater transmission distances, but comes at a higher cost per meter. 

For more information on this, please see [the link here](http://www.multicominc.com/training/technical-resources/single-mode-vs-multi-mode-fiber-optic-cable/)

##### **Well, what NIC's do I need?**

Depending on the use, a general all around 10Gb (with SFP+) card will be Chelsio cards, depending on the model such as the T420-CR which supports 2 SFP+'s. It is well favored for use by iXsystems (who make TruNAS and FreeNAS) as well as ESXi,Windows, and OSX.

I, DXM765 use the Chelsio T420 CR cards in my ESXi hosts and my FreeNAS 9.10 server with no issues, and had it functioning in my Mac Pro 2009 as well without issue; they are pretty solid cards, are cheap (~140$) and the SFP+'s are ~30$ each as cheap as 15$ or so.

Another commonly used 10G card is the Mellanox ConnectX-2, as are any of the Intel X520 series, though they tend to be pricier. Both have good support under Linux, Windows, and FreeBSD/FreeNAS (though the Mellanox are best used under the most current version).

From /u/wolffstarr: [Econo 10GbE Homelab hardware config](https://www.reddit.com/r/homelab/comments/54nsu5/10gb_switch_question/d83keva/) Oct, 2016

Graphic: [Physical Terminations Guide](http://packetlife.net/media/library/22/physical_terminations.pdf)

## Infiniband

While Ethernet is considered the gold standard amongst communication at the data-link level, there are other major standards used by a lot of commercial equipment, one of which is Infiniband. For applications that require incredibly high throughput and low latency, I've found that aging Infiniband equipment can be a very cost effective way of providing this connection. Keep in mind that like fibre-channel and Ethernet, Infiniband is a data-link layer protocol. In order to connect Infiniband devices to an ETH/FC network, you'll need some form of router, bridge, or gateway device that can talk both protocols. 

### Infiniband Standards

##### **SDR**

10Gbps connection that uses a CX4 connector. Very old equipment, but very cheap!

##### **DDR**

DDR Infiniband is the second iteration of the standard. It operates at 20Gbps (16Gbps after throughput loss due to encoding) and uses either CX-4 or QSFP. Most DDR devices I've seen use CX-4. Personal opinion: CX-4 is such an ugly connector. Who designed that? Topspin switches are cheap and cool for learning Infiniband, and most of them operate on this standard.

##### **QDR**

Switches that operate to this standard usually provide connections rated at a throughput of 40Gbps (32Gbps after encoding loss) and a latency significantly lower than Ethernet's. The connection type for most 40Gb Infiniband is (QSFP+). A lot of newer Mellanox switches offer something they call VPI, which allows configuration on a port by port basis as to which protocol you'd like to use (Ethernet or Infiniband). I personally like this feature, because it allows for flexibility within my lab. 

Before they were bought out by 100 different companies, there was a company called Voltaire that made QDR switches. If you're looking for the cheapest QDR switch you can find, that's probably a route worth exploring.

##### **FDR-10/FDR**

The F stands for F@&% that's expensive! Alternatively it stands for FAST. I run an SX6018 at home. It draws about 40W under a modest load and is the quietest IB switch I've ever owned.

### Networking with Infiniband

Infiniband uses a subnet manager all to its own. Most newer switches come with this feature built-in. This feature will need enabled before you can connect hosts to the network. Some of the older switches out there do not have this functionality. If you have a Linux box on your network, you can use your package manager to download "OpenSM". OpenSM is a subnet manager that you can install on a host machine in order to get hooked up to your switch. As far as I'm aware, you should only ever need one machine running the subnet manager in order to connect all of your machines to the switch.