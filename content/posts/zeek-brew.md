---
title: "Brew #4 - Zeek"
date: "2026-12-11"
layout: "post"
tags:
    - "Security"
    - "Brew"
---

Here’s your fresh brew for this week!  (Issues brewed: 4) 

This week’s blend - Zeek!

zeek, and you shall find 

What is zeek? 

It is a powerful tool for analyzing network traffic and monitoring network security. It is passive in nature, and is used as a monitor to support investigations of suspicious or malicious activities. 

The major component that can be derived from zeek - is the extensive logs describing network activity, not just connections on the wire but also application-layer transcripts. 

It writes such logs into structured tab-separated or JSON log files suitable for post-processing with external software. For example a connection log (conn.log) it can look like this 

```
 ts      uid     id.orig_h       id.orig_p       id.resp_h       id.resp_p       proto   service  duration        orig_bytes      resp_bytes      conn_state      local_orig      local_resp       missed_bytes    history orig_pkts       orig_ip_bytes   resp_pkts       resp_ip_bytes    tunnel_parents  ip_proto
1747147647.668533       CgnovV3tXhiyU385S       192.168.1.8     52917   192.0.78.212    80       tcp     http    0.098478        71      377     SF      T       F       0       ShADadFf 6       335     4       549     -       6
1747147654.275660       Cr9BdR12amVJ5y2dE9      192.168.1.8     52918   192.0.78.150    80  
```

(This is a cut and from a demo of zeek - and no, these values are not attributed to me - I am not doxxing myself :p) 

Its not just this, its efforts can be extended to detecting malware by interfacing to external registries and reporting vulnerable versions of software seen on the network, IDing popular web applications SSH brute-forcing and more. 

BUT WAIT, THERES MORE. 

It even provides its own domain-specific Turing-complete (means that the language is capable of expressing general computational logic) scripting language for expressing arbitrary analysis tasks. Think of the Zeek language as a “domain-specific Python” (or Perl): just like Python, the system comes with a large set of pre-built functionality (the “standard library”), yet users can also put Zeek to use in novel ways by writing custom code.

A random fact to end today's brew - the original software was called ‘Bro’ , and is even named as that n its paper (fact check: https://www.usenix.org/legacy/publications/library/proceedings/sec98/full_papers/paxson/paxson.pdf), all they way back in ’95-’98. 

Hope you learnt something new today, and see y’all next week for more :D