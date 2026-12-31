---
title: "Brew #2 - OpenTofu"
date: "2026-11-27"
layout: "post"
tags:
    - "CNCF"
    - "Brew"
---

Here’s your fresh brew for this week!  (Issues brewed: 2) 

This week’s blend - OpenTofu!

OpenTofu is a tool, Infrastructure as Code tool to be precise - that allows one to define, provision and manage infrastructure using config files, rather than manually creating resources. (Infrastructure here means to all the underlying computer resources required to build an application or system)

Its whole purpose is to let one describe the wanted infrastructure, and automatically create and modify said infrastructure. Ideally, in a real-world scenario, an application would require so many things like multiple vms, Kubernetes pods, databases, virtual networks and more.  Manually, this becomes time-consuming and sometimes even erroneous. But with open tofu, just spending a minuscule amount of that time to write config files - it does everything, fewer errors, lesser time taken. 

A couple of features: 
* Resource Graph Execution - Automatically builds a dependency graph of all resources - to parallelize operations. 
* Plan Generation - Generates an exec plan, showing what will be created, modified or destroyed before applying changes.
* State Management -  Maintains a state file that tracks the resources OpenTofu manages and their relationship with the configuration.
* Provider Ecosystem - Uses providers to interact with different platforms and services, such as AWS, Azure, Google Cloud and Kubernetes. 

To digress a bit - this project was born out of a licensing controversy (or as I like to put it, a lil bit of spite :P). 
In 2023, HashiCorp changed Terraform’s (terraform being the original project) License from an open source Mozilla one (MPL 2.0) to a business source license. The community was not happy with this decision, and hence organizations came together to create OpenTofu - a Terraform fork under the Linux Foundation :) 

Hope you learnt something new today, and see y’all next week for more :D