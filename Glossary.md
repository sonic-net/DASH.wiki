---
title: Glossary
description: Network terminlogy definitions 
author: 
last update: 12/28/2021
---

<p style="font-size:1.5em;">
<a href="#a" >A</a> <a href="#b">B</a> <a href="#c" >C</a> <a href="#d">D</a> <a href="#e" >E</a> <a href="#f">F</a> <a href="#g" >G</a> <a href="#h">H</a> <a href="#i" >I</a> <a href="#j">J</a> <a href="#k" >K</a> <a href="#l">L</a> <a href="#m" >M</a> <a href="#n">N</a> <a href="#o" >O</a> <a href="#p">P</a> <a href="#q" >Q</a> <a href="#r">R</a> <a href="#s" >S</a> <a href="#t">T</a> <a href="#u" >U</a> <a href="#v">V</a> <a href="#w" >W</a> <a href="#x">X</a> <a href="#y" >Y</a> <a href="#z">Z</a>  
</p>

<hr style="border-top: 2px dashed blue"/>

## A ##

### ASIC ###  

An **Application specific integrated circuit (ASIC)** is an integrated circuit (IC) chip customized for a particular use, rather than intended for general-purpose use. For example, a chip designed to run in a digital voice recorder is an ASIC. ASIC chips are typically built using metal-oxide-semiconductor (MOS) technology, as MOS integrated circuit chips. For more information, see [Application specific integrated circuit](https://en.wikipedia.org/wiki/Application-specific_integrated_circuit).



## D ##

### DASH ###  

Microsoft Azure has created a sub-group of [SONiC](#sonic) (Software for Open Networking in the Cloud) that extends SONiC’s functionality to stateful workloads also known as **Disaggregated APIs for SONiC Hosts** or SONiC DASH. The goals are the following:

- With the help of network hardware vendors, create an open forum that capitalizes on the use of **programmable networking hardware** including [SmartNICs](https://blogs.nvidia.com/blog/2021/10/29/what-is-a-smartnic/), SmartToRs, SmartAppliances. 
- Optimize [Stateful L4](#stateful-l4) performance and connection scale by 10x or even 100x when compared to implementations that make extensive use of software. As host networking in the cloud is performed at L4 the resulting performance improvements should be truly significant.


## O ##

### Overlay  
The overlay folder is designated for the DASH APIs.  Please note, the overlay router is not the same as the SONiC router.  The DASH overlay API will be exposed for flexibility (and to refrain from introducing customer attributes into the SAI community).  There will be no overlap between SAI/DASH APIs and DASH APIs.  For now we consider the DASH API to be 'NB', SAI is 'SB'.


## S ## 

### SAI ### 

The **Switch Abstraction Interface** (SAI) is a hardware abstraction model for switching silicon (ASICs). It is an open-source framework that allows [ASIC](#asic)s to be represented in software. This means you can use a Broadcom ASIC the same way as one from Mellanox or Cavium XPliant. This framework let developers target switching platforms in an agnostic way; as long as you have the necessary ASIC driver, you’re good to go. SAI locates the abstraction in the **user space**, while other frameworks, such as switchdev, locate the abstraction in the kernel space. Microsoft open sourced SAI in 2015. 

### SDN ### 

The **Software-defined networking** (SDN) technology is an approach to network management that enables dynamic, programmatically efficient network configuration in order to improve network performance and monitoring, making it more like cloud computing than traditional network management. SDN is meant to address the fact that the static architecture of traditional networks is decentralized and complex while current networks require more flexibility and easy troubleshooting. SDN attempts to centralize network intelligence in one network component by **disassociating the forwarding process of network packets (data plane) from the routing process (control plane)**. 

The **control plane consists of one or more controllers, which are considered the brain of the SDN network where the whole intelligence is incorporated**. However, the intelligent centralization has its own drawbacks when it comes to security, scalability and elasticity and this is the main issue of SDN.

SDN was commonly associated with the OpenFlow protocol (for remote communication with network plane elements for the purpose of determining the path of network packets across network switches) since the latter's emergence in 2011. However, since 2012 OpenFlow for many companies is no longer an exclusive solution, they added proprietary techniques. These include Cisco Systems' Open Network Environment and Nicira's network virtualization platform. For more information, see [Software-defined networking](https://en.wikipedia.org/wiki/Software-defined_networking).


### Stateful L4 ###

The stateful layer-4 (L4) load balancers scale out services hosted in cloud datacenters by mapping packets destined to a service with a virtual IP address (VIP) to a pool of servers with multiple direct IP addresses (DIPs or DIP pool). L4 load balancing is a critical function for inbound trac to the cloud and trac across tenants. A study reports that an average of 44% of cloud trac is VIP trac and thus needs load balancing function. For more information see [Making Stateful Layer-4 Load Balancing Fast and
Cheap Using Switching ASICs](http://cs.yale.edu/homes/yu-minlan/writeup/sigcomm17.pdf). 


### SONiC ###

Microsoft has pioneered the **Software for Open Networking in the Cloud** (SONiC), for network switch operations and management. It is a **collection of software networking components** required to build network devices with rich functionality and addresses the following main requirements, when runnig a cloud platform like Microsoft Azure:

- Use best-of-breed switching hardware for the various tiers of the network.
- Deploy new features without impacting end users.
- Roll out updates securely and reliably across the fleet in hours instead of weeks.
- Utilize cloud-scale deep telemetry and fully automated failure mitigation.
- Enable software-defined networking software to easily control all hardware elements in the network using a unified structure to eliminate duplication and reduce failures.

Microsoft open-sourced this innovation to the community, making it available on [SONiC GitHub](https://azure.github.io/SONiC/) repository.  It can **run on various switching platforms conformant to the [SAI](#sai) Switch Abstraction Interface specification**. SONiC enables cloud operators to take advantage of hardware innovation while giving them a **framework to build upon an open source code for network switch apps and the ability to integrate with multiple platforms**.  For more information, see [SONiC: The networking switch software that powers the Microsoft Global Cloud](https://azure.microsoft.com/en-us/blog/sonic-the-networking-switch-software-that-powers-the-microsoft-global-cloud/). 


![Sonic-context](images/generic/SONiC-context.jpg)
<figcaption><i>Simplified view of the SONiC context</i></figcaption><br/>




## U ##

### Underlay