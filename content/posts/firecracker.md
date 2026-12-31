---
title: "Open Source Friday #31 - firecracker"
date: "2026-11-13"
layout: "post"
tags:
    - "virtualization"
    - "OSF"
---

Firecracker is an open source virtualization technology that is purpose-built for creating and managing secure, multi-tenant container and function-based services that provide serverless operational models. It works with something called 'MicroVMs' -- lightweight virtual machines, providing the security and isolation features from a VM and the flexibility and speed from containers. 

The main component  is a virtual machine monitor (VMM) that uses the Linux Kernel Virtual Machine (KVM) to create and run microVMs. It excludes unnecessary devices and guest-facing functionality to reduce the memory footprint and attack surface area of each microVM. This improves security, decreases the startup time, and increases hardware utilization.

Starts off with one VVM process, that exposes the api endpoint to the host once started. The endpoint could be used to configure the number of vCPUs, the memory size, 
add more network interfaces, and so much more. 

It is used to run serverless functions, container workloads, and ephemeral jobs with strong isolation and fast startup, such as in AWS Lambda, AWS Fargate, and platforms like Fly.io and Northflank.

It was started by AWS, and now open sourced under the Apache 2.0 License! 

Repository Link: https://github.com/firecracker-microvm/firecracker

And with this, my OSF journey comes to an end :) 

**(i have now moved on to writing brews - longer versions with more practical usages)**