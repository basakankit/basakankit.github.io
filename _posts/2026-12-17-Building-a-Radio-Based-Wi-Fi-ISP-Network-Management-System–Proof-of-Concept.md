---

layout: post
title:  "Building a Radio-Based Wi-Fi ISP | Network Management System (NMS) – Proof of Concept | WrispNMS"
date: 2026-12-17 
tags: [Network Management System, DIY, ISP, Wi-Fi, Radio, POC, Proof-of-concept]
---

Have you ever thought of building your own Wi-Fi network that provides fast, reliable, and affordable internet connectivity?

Well, with the help of outdoor Wi-Fi radios covering a larger area than traditional home-based Wi-Fi routers, we can extend wireless broadband connectivity across multiple homes and communities without relying on individual wired internet connections for every household. By connecting multiple homes through strategically deployed radios managed by an NMS, we can eliminate the need for individual routers in every home, creating a shared, scalable wireless network that makes high-speed internet more accessible and economical.

In this blog post, I will demonstrate WrispNMS, the Network Management System (NMS) I have designed and developed, helps to deploy and manage internet connectivity with Wi-Fi Radios. NMS can be further integrated with DHCP, RADIUS etc., to build a Do-It-Yourself (DIY) ISP and provide internet connectivity with Wi-Fi Radios to a vast user base.

![Arranging Folders]({{ "/assets/nms/nms_bigger_pic.png" }})

The NMS registers, monitors and manages Wi-Fi radios and the connected user devices using SSIDs (similar to usernames in a way), IP addresses and MAC addresses helping to provide Wi-Fi connectivity at scale.

In the below demonstration, to simulate the networking infrastructure of Wi-Fi Radios and User devices I have used Virtual Machines.

{% include youtube.html id="guySt5Nu600" %}

The NMS is designed for easier onboarding of users providing a customer portal having features like an authentication system (with register, login and reset password via email), network & security configuration along with Wi-Fi parameters.


The administrator portal acts as the center stage of NMS which helps in monitoring radio and user devices with IP addresses, MAC addresses, heartbeats (if radio is healthy/unhealthy), online/offline.
Also there are features to make changes or updates to radio or customer settings to troubleshoot in case of network errors or downtime. There is also a map feature to oversee radio activity at a glance.

![Arranging Folders]({{ "/assets/nms/nms_screen.png" }})

Next, to simulate Wi-Fi radios and user device I have configured Virtual Machines with network adapters and a python script for connecting to NMS endpoints with API. Radio VM has also been configured to route network traffic by enabling IPv4 forwarding. This demonstrates a local internet where the User Device VM is successfully tested by pinging google.com. The ping follows the route from User Device VM <-> Radio01 VM <-> NMS <-> internet.

Below diagram shows architecture of network simulation using Virtual Machines,

![Arranging Folders]({{ "/assets/nms/architectureVM.png" }})


The architecture is designed with real-world ISP deployment in mind, with scope for integration with DHCP, RADIUS and DNS services. Containerization and Kubernetes are potential future approaches for supporting scalability as the network grows.


![Arranging Folders]({{ "/assets/nms/nms_realworld.png" }})

Further the Wi-Fi radio can be deployed with OpenWrt firmware and Wi-Fi 7 (or any other version) for delivering high-speed connectivity and greater bandwidth, helping network infrastructure to support demanding higher AI workloads in today's world eg. Vehicle-to-vehicle(V2V) communication in crowd-sourced hazard detection on roads in semi-autonomous/autonomous vehicles, support immersive experience in metaverse etc. 

![Arranging Folders]({{ "/assets/nms/future_scope.png" }})

So, by integrating WrispNMS, Wi-FI Radios and some other software/hardware components you can easily deploy an ISP and provide internet connectivity to people through Wi-Fi in remote and urban areas fostering digital inclusiveness irrespective of the region.


