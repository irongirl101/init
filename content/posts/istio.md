---
title: "Open Source Friday #30 - istio"
date: "2026-10-30"
layout: "post"
tags:
    - "istio"
    - "cncf"
    - "OSF"
---

Istio is an open source service mesh that layers transparently onto existing distributed applications. Istio’s powerful features provide a uniform and more efficient way to secure, connect, and monitor services. Istio is the path to load balancing, service-to-service authentication, and monitoring – with few or no service code changes. Istio's control plane provides an abstraction layer over the underlying cluster management platform, such as Kubernetes.

It is composed of 3 components: 
- Envoy - Proxies per microservice to handle ingree/egress traffic between services in the cluster and from a service to external services. The proxies form a secure microservice mesh providing a rich set of functions like discovery, rich layer-7 routing, circuit breakers, policy enforcement and telemetry recording/reporting functions.
- Ztunnel - A lightweight data plane proxy written in Rust, used in Ambient mesh mode to provide secure connectivity and observability for workloads without sidecar proxies.
- Istiod - The Istio control plane. It provides service discovery, configuration and certificate management.

As it goes with any CNCF project, it goes a lot more in depth -- as you will see when i give the repository links. They manage their issues, prioritization everything on gh, and each issue is assigned a priority. 

Repository Links: 
Istio - https://github.com/istio/istio
Main Organization link: https://github.com/istio 
Under this org, you can find istio-api, ctl, security, pilot, proxy, ztunnel and more
