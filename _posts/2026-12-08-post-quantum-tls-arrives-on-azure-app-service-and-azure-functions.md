---
title: "Post-Quantum TLS Arrives on Azure App Service and Azure Functions"
date: 2026-12-08
categories: [News, "Security"]
tags: [azure, "app-service", "azure-functions", "post-quantum", "tls"]
---

Your web apps and functions are about to get quantum-resistant transport security without you changing a line of code. **Post-quantum TLS key exchange is now generally available** for Azure App Service and Azure Functions.

Compatible TLS 1.3 clients automatically negotiate the hybrid **X25519MLKEM768** key exchange, which combines classical X25519 with the post-quantum ML-KEM-768. The rollout is happening in public Azure, so protection against "harvest now, decrypt later" attacks comes built in for clients that support it.

Curious about how the rollout works and what your clients need? Check the details in the announcement. [Dive into the full technical breakdown here](https://azure.microsoft.com/updates?id=582748)