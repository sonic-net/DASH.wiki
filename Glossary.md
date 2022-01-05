<p style="font-size:1.5em;">
<a href="#a" >A</a> <a href="#b">B</a> <a href="#c" >C</a> <a href="#d">D</a> <a href="#e" >E</a> <a href="#f">F</a> <a href="#g" >G</a> <a href="#h">H</a> <a href="#i" >I</a> <a href="#j">J</a> <a href="#k" >K</a> <a href="#l">L</a> <a href="#m" >M</a> <a href="#n">N</a> <a href="#o" >O</a> <a href="#p">P</a> <a href="#q" >Q</a> <a href="#r">R</a> <a href="#s" >S</a> <a href="#t">T</a> <a href="#u" >U</a> <a href="#v">V</a> <a href="#w" >W</a> <a href="#x">X</a> <a href="#y" >Y</a> <a href="#z">Z</a>  
</p>

<hr style="border-top: 2px dashed blue"/>

## A ##

### ACL - Access Control List

### Appliance ###
Server with SmartNics installed

### ARP - Address Resolution Protocol

### ASN - Autonomous System Number

### AZ
Availability Zones are unique physical locations within an Azure region, designed to provide a software and networking solution to protect against datacenter failures, and to provide increased high availability (HA) to our customers. See [Build solutions for high availability using availability zones](https://docs.microsoft.com/en-us/azure/architecture/high-availability/building-solutions-for-high-availability).

## B ##

### BGP - Border Gateway Protocol

### Baremetal
Entire node not running any custom SDN software (connected to “SDN”/”VNET” via “intelligent” router/appliance)

## C ##

### Cluster ### - Collection of Nodes across different Racks

### Connection ### - Control plane communication between sender and receiver (usually involves handshake)

### Customer Address - (visible inside Customer VM)

## D ##

## E ##

## F ##

## G ##

## H ##

## I ##

## J ##

## K ##

## L ##

## M ##

## N ##

## O ##

### Overlay  
The overlay folder is designated for the DASH APIs.  Please note, the overlay router is not the same as the SONiC router.  The DASH overlay API will be exposed for flexibility (and to refrain from introducing customer attributes into the SAI community).  There will be no overlap between SAI/DASH APIs and DASH APIs.  For now we consider the DASH API to be 'NB', SAI is 'SB'.

## P ##

## Q ##

## R ##

## S ## 

### SAI ### 

The **Switch Abstraction Interface** (SAI) is a hardware abstraction model for switching silicon (ASICs). It is an open-source framework that allows [ASIC](#asic)s to be represented in software. This means you can use a Broadcom ASIC the same way as one from Mellanox or Cavium XPliant. This framework let developers target switching platforms in an agnostic way; as long as you have the necessary ASIC driver, you’re good to go. SAI locates the abstraction in the **user space**, while other frameworks, such as switchdev, locate the abstraction in the kernel space. Microsoft open sourced SAI in 2015. 

### SDN ### 

The **Software-defined networking** (SDN) technology is an approach to network management that enables dynamic, programmatically efficient network configuration in order to improve network performance and monitoring, making it more like cloud computing than traditional network management. SDN is meant to address the fact that the static architecture of traditional networks is decentralized and complex while current networks require more flexibility and easy troubleshooting. SDN attempts to centralize network intelligence in one network component by **disassociating the forwarding process of network packets (data plane) from the routing process (control plane)**. 

The **control plane consists of one or more controllers, which are considered the brain of the SDN network where the whole intelligence is incorporated**. However, the intelligent centralization has its own drawbacks when it comes to security, scalability and elasticity and this is the main issue of SDN.

SDN was commonly associated with the OpenFlow protocol (for remote communication with network plane elements for the purpose of determining the path of network packets across network switches) since the latter's emergence in 2011. However, since 2012 OpenFlow for many companies is no longer an exclusive solution, they added proprietary techniques. These include Cisco Systems' Open Network Environment and Nicira's network virtualization platform. For more information, see [Software-defined networking](https://en.wikipedia.org/wiki/Software-defined_networking).

### Smart ToR ### - what does this mean in relation to DASH

## T ##

## U ##
### Underlay
Routing and tunneling, managed by BGP.  Controlled by SONiC via SAI.  

## V ##

## W ##

## X ##

## Y ##

## Z ##



