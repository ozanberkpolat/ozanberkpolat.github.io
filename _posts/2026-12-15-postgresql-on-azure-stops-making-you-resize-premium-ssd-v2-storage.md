---
title: "PostgreSQL on Azure Stops Making You Resize Premium SSD v2 Storage"
date: 2026-12-15
categories: [News, Databases]
tags: [azure, postgresql, storage, premium-ssd-v2]
---

Running out of disk on a busy PostgreSQL server is never a good moment. Azure Database for PostgreSQL now offers **storage autogrow for Premium SSD v2**, so growing data volumes no longer mean manual resizing or an interrupted workload.

The feature is **generally available**. The article also contrasts it with Premium SSD, where each automatic growth step *doubles* the storage capacity, so the Premium SSD v2 behavior is worth a close look if you plan capacity or watch costs.

If you run PostgreSQL on Azure and want fewer late-night storage alerts, this one is worth a read. [Dive into the full technical breakdown here](https://azure.microsoft.com/updates?id=580100)