---

layout: post
title:  "Building a Radio-Based Wi-Fi ISP | Network Management System (NMS) – Proof of Concept"
date: 2026-12-17 
tags: [Network Management Sytem, DIY, ISP, Wi-Fi, Radio, POC, Proof-of-concept]
---

Have you ever though of building your own Wi-Fi network?

Well its actually not that complicated and with a bit of integration of some software/hardware components you can easily deploy a ISP and provide internet connectivity through Wi-Fi to people in remote and urban areas fostering digital inclusiveness iressepective of the region. 

In this blog post, I will demonstrate how with the Network Management System(NMS) I have designed and developed, helps to deploy and manage internet connectivity with Wi-Fi Radios. NMS can be further integrated to build a Do-It-Yourself(DIY) ISP and provide internet connectivity with Wi-Fi Radios to a vast user base.

The NMS registers, monitors and manages Wi-Fi radios and the connected user devices using SSIDs(Usernames in a way), IP addresses and MAC addresses helping to provide Wi-Fi connectivity at scale.

In the demonstration to simulate the networking infrastructure of Wi-Fi Radios and User devices I have used Virtual Machines.

{% include youtube.html id="guySt5Nu600" %}

The NMS is designed for easier onboading of users providing a customer portal having features like authentication system (with register, login and reset password with email), network & security configuration along with Wi-Fi parameters.


The Admininstrator portal acts as the center stage of NMS which helps in monitoring Radio and User Devices with IP addresses, MAC addresses, heartbeats (if radio is healthy/unhealthy), online/offline.
Also there are features to make changes or updates to customer or radio setting to troubleshoot in case of network errors or downtime. There is also a map feature to oversee radio activity at a glance.

![Arranging Folders]({{ "/assets/nms/nms_screen.png" }})

Next, for simulation of Wi-Fi Radios and user device I have configured Virtual Machines with network adapters and python script for connecting to NMS endpoints with API. Radio VM has also been configured to route network traffic by enabling IPv4 forwarding. This demonstrates a local internet where the User Device VM is succesfully tested by pinging google.com. The ping followes the route from User Device VM <-> Radio01 VM <-> NMS <-> internet.

Below diagram shows architecture of network simulation using Virtual Machines,

![Arranging Folders]({{ "/assets/nms/architectureVM.png" }})

The architecture is designed with potential real-world ISP deployment in mind, with scope for integration with DHCP, RADIUS and DNS services. Containerization and Kubernetes are potential future approaches for supporting scalability as the network grows.

![Arranging Folders]({{ "/assets/nms/nms_bigger_pic.png" }})

![Arranging Folders]({{ "/assets/nms/nms_realworld.png" }})

Futher the Wi-Fi Radio can be deployed with openWrt firmware and Wi-Fi 7 (or any other version) for delivering high-speed connectivity and greater bandwith helping network infrastructure to support demaning higher AI compute in todays world eg. Vehicle-to-vehicle(V2V) communication in crowd-sourced hazard detection on roads in semi-autonomous/autonomous vehicles, support immersive experience in metaverse etc. 

![Arranging Folders]({{ "/assets/nms/future_scope.png" }})


