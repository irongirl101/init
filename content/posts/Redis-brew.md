---
title: "Brew #3 - Redis"
date: "2026-12-04"
layout: "post"
tags:
    - "DBMS"
    - "Brew"
---

Here’s your fresh brew for this week!  (Issues brewed: 3) 

This week’s blend - Redis! 
(I apologize to all the affected fellow 3rd year folks given we had our DBMS paper today :P) 

First off - what is Redis? 
It is an NoSQL key-value based database - built for real-time data-driven applications. It is considered to be one of the fastest, feature-rich cache, data structure server and vector+document query engine. 

It supports many datatypes like strings, hashes, sets, lists and even JSON - not just key-value pairs!   It also supports other non-built-in data structures due to its modules API (modules here make it possible to to extend Redis functionality - by exporting a handwritten C header file as an API) 

Redis is fast due to it keeping data primarily in memory - allowing it to avoid the overhead of disk access for normal read/write operations. It uses highly optimized data structures like hash tables, skip lists, and even linked lists, depending on the use case (ofc) . All of these allow Redis to achieve a sub-millisecond latency for many workloads. 

Despite it being an in-memory database, it can save data to disk using RDB (Redis DB duh), and AOF (append-only files) - it can survive restarts! 

It has become the de facto standard for use cases like caching, session management, Full-Text Searches (searches across the full file or text), inter-service communications and vector search!

Another thing that I personally find interesting about Redis is that it’s a framework for publish and subscriber architecture! This allows applications to publish messages to channels and have other applications subscribe to them. This is super useful for real-time notifications and messaging .(messages being anything that needs to be communicated with from one application to the other application). 

Sticking with last week’s digress theme - Redis was built out of pure necessity. Salvatore Sanfilippo (or antirez) built it when he was working on a real-time web analytics system back in 2009 - to handle heavy workloads. 

Hope you learnt something new today, and see y’all next week for more :D
