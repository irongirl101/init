---
title: "Brew #1 - K8s"
date: "2026-11-20"
layout: "post"
tags:
    - "k8s"
    - "Brew"
---

Here’s your fresh brew for this week!
(Issues brewed: 1)  

K8s, is one of the largest open-sourced repositories out there and quite an important one too. It provides a system for maintaining containerized applications across multiple hosts. (container - it is a running instance of a packaged application bundling the libraries and code required to run the app - easy management) 

To tell briefly, it provides mechanisms to deploy containers, maintain them, and scale them. It is built upon 15 years of experience of running production workflows at Google - combined with the best ideas and practices from the community. 

What K8s can do (including the obvious XP): 
- Automated rollouts and rollbacks to the application without killing any of the deployed instances. 
- Service discovery and load balancing - removes the requirement for the application modification to use an unfamiliar service discovery mechanism. 
- Storage Mechanism - automatically mount the storage system - local, cloud or network. 
- Self-Healing - automatically restarting containers that crash, replacing pods (pods contain all the important functions for an app deployed), reattaching storage and can self-heal even at the node (nodes - parts of the k8s architecture). 
- Heavily extensible - add features to the cluster without changing the upstream source code.
- And more :) 
It is one of the most fundamental things for one to learn, as it powers the infrastructure behind almost every major digital service we use daily. 

Hope you learnt something new today, and see y’all next week for more :D