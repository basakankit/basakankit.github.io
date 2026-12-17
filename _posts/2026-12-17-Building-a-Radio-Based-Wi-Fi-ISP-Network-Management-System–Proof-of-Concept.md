---

layout: post
title:  "Building a Radio-Based Wi-Fi ISP | Network Management System (NMS) – Proof of Concept"
date: 2026-12-17 
tags: []
---

Have you ever though of building your own Wi-Fi network?\
Well its actually not that complicated and with a bit of integration of some software/hardware components you can easily deploy a ISP and provide internet connectivity through Wi-FI to people in remote and urban areas fostering digital inclusiveness iressepective of the region. 

In this blog post, I will demonstrate how with the Network Management System(NMS) I have designed and developed which helps to deploy and manage Wi-Fi. It can be further integrated to build a DIY ISP and provide internet connectivity with Wi-Fi Radios to a vast user base.

The NMS registers, monitors and manages Wi-Fi radios and the connected user devices using SSIDs(Usernames in a way), IP addresses and MAC addresses helping you to provide Wi-Fi connectivity at scale.

In the demonstration to simulate the networking infrastructure of Wi-Fi Radios and User devices I have used Virtual Machines.

{% include youtube.html id="guySt5Nu600" %}

The NMS is designed for easier onboading of users providing a customer portal having features like authentication system (with register, login and reset password with email features), network & security configuration along with Wi-Fi parameters.


The Admininstrator portal acts as center stage of NMS which helps in monitoring, approving Radio Device with IP addresses, MAC addresses, heartbeats (if radio is health/unhealth), online/offline.
Along with features to make changes or updates to customer or radio setting to troubleshoot in case of network errors or downtime. There is also a map feature to oversee radio activity at a glance.

![Arranging Folders]({{ "/assets/nms/nms_screen.png" }})

Next, for simulation of Wi-Fi Radios and user device have configured Virtual Machines, building a local internet where the User Device VM succesfully pings google.com by following a router from User Device VM <-> Radio01 VM <-> NMS <-> internet.

Below diagram shows architecture of network simulation using Virtual Machines,

![Arranging Folders]({{ "/assets/nms/architectureVM.png.png" }})

VM's have been configured with network adapters and Radio VM has also been configured to route network traffic from user by enabling IPv4 forwarding.

