---
title: "Application Gateway Can Finally Hide Its Server Header"
date: 2026-12-04
categories: [News, Networking]
tags: [azure, application-gateway, security, hardening]
---

Every response your gateway sends can tell an attacker what sits in front of your apps. **Azure Application Gateway** now lets you stop that leak at the edge.

The feature is now *generally available*. You can disable gateway-identifying information in the **Server HTTP response header** and in the **default error pages**. That gives you more control over which infrastructure details clients see, which helps when you align with security and compliance requirements that ask for less information exposure.

If you run public-facing workloads behind Application Gateway, this is a small change with a clear hardening payoff. [Dive into the full technical breakdown here](https://azure.microsoft.com/updates?id=582734)