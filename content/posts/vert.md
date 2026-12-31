---
title: "Open Source Friday #29 - VERT"
date: "2026-10-23"
layout: "post"
tags:
    - "vert"
    - "files"
    - "OSF"
---

VERT is a file conversion utility that uses WebAssembly to convert files on your device instead of a cloud. It supports images, audio, documents, and even video conversions. All files are converted completely on-device; this means that there's no delay between sending and receiving the files from a server -- and they will not be able to see any file you upload. 

Some notable features: 
- No file size limits 
- Supports over 250+ file formats 
- Extremely user friendly interface 

However, the video processing might require some server side processing via FFmpeg wrapper built in Rust -> This allows convert videos using the full capacity of your computer, which results in more conversions supported and being much faster (or a server somewhere, if you know what you're doing), and the VERT web interface reaches out to it in order to convert your videos, if it requests for it. You can very easily locally host this (via vertd, aka their solution to crappy video conversion services.). 

Repository Link: https://github.com/VERT-sh/VERT
Link for conversion: https://vert.sh
Vertd Link: https://github.com/VERT-sh/vertd