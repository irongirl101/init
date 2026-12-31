---
title: "Brew #6 - Istio"
date: "2026-12-26"
layout: "post"
tags:
    - "CNCF"
    - "Brew"
---

Here’s your fresh brew for this week!  
(Issues brewed: 6) 

This week’s blend - Istio!

Istio is an open source service mesh that layers transparently onto existing distributed applications. Its powerful features provide a uniform and more efficient way to secure, connect, and monitor services. It also helps with load balancing, service to service authentication and monitoring- with almost no extra service charge. 

Istio basically provides an abstraction layer over the underlying cluster management platform - such as k8s. Its majorly composed of 3 parts - Envoy (process ingress, egress traffic between services), Ztunnel (secure connectivity and observability), Istiod (discovery, config and cert management).

Istio enables policy enforcement and mesh monitoring from a single centralized control point, independent of application evolution. As a result, operators can ensure continuous policy compliance through a simplified management plane.  

A feature I wanna deep dive into are canary deployments - istio would be able to send traffic to a new version of the application without requiring a dev to change the application code itself. The dev could also send it to a select percent of users. For example, check out this yaml: 


apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: payment
spec:
  hosts:
    - payment
  http:
    - route:
        - destination:
            host: payment
            subset: v1
          weight: 90
        - destination:
            host: payment
            subset: v2
          weight: 10


This would tell istio to send v1 to 90% of the traffic, and v2 to 10%. This way, the dev could gradually increase traffic to the new version, than risking a full deployment at once. (Also, The VirtualService references subsets v1 and v2, but those subsets must be defined in a DestinationRule).

As a bit of a digress - The project was started by teams from Google and IBM in partnership with the Envoy team from Lyft. It’s been developed fully in the open on GitHub! And istio in greek means sail (which would explain their logo) 

Hope you learnt something new today, and see y’all next week for more :D
