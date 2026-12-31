---
title: "Brew #5 - Ghidra"
date: "2026-12-18"
layout: "post"
tags:
    - "Reverse-Engineering"
    - "Brew"
---
Here’s your fresh brew for this week! 
(Issues brewed: 5) 

This week’s blend - Ghidra! 

(Props to LaurieWired for introducing me to this really cool framework :)) 

Ghidra is a software reverse engineering framework, created and maintained by the NSA (yes, from the United States of Murica) research directorate .It includes a suite of full-featured, high end software analysis tools, that enable users to analyze compiled code on a variety of platforms including Windows, macOS, and Linux. 

Capabilities include 
- disassembly (converts machine code to assembly - making it easier to understand what the code is doing at the processor level)
- decompilation  (converts assembly locations to C-like pseudocode) 
- graphing (visualizes how different functions and code paths connect - understanding path flow) 
- scripting (allows automating repetitive analysis tasks - instead of manually going thru)  
along with so much more. Ghidra supports a wide variety of processor instruction sets and executable formats and can be run in both user-interactive and automated modes. 

You can also create your own Ghidra extension components and/or scripts using Java or Python.

For example, look at the following script. It retrieves all the functions Ghidra has identified in a binary and prints their names and addresses


fm = currentProgram.getFunctionManager()
functions = fm.getFunctions(True)

for function in functions:
    name = function.getName()
    address = function.getEntryPoint()

    print("Function: {} | Address: {}".format(name, address))


NSA has applied Ghidra SRE capabilities to a variety of problems that involve analyzing malicious code and generating deep insights for SRE analysts who seek a better understanding of potential vulnerabilities in networks and systems.  
One particularly interesting application is malware analysis!

The US Army Research Laboratory published a technical exercise involving a Remote Access Trojan (RAT) called ArchDeus. The objective was to reverse engineer the malware and understand how it communicated with its Command-and-Control (C2) server (essentially, a server that an attacker uses to remotely issue instructions to infected machines). Ghidra was used to inspect the compiled malware and help uncover how it operated.

As a digression - this project only recently became open sourced in 2019, till when it was developed internally!

Hope you learnt something new today, and see y’all next week for more :D