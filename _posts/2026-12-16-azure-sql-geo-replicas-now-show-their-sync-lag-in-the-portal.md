---
title: "Azure SQL Geo Replicas Now Show Their Sync Lag in the Portal"
date: 2026-12-16
categories: [News, "Databases"]
tags: [azure, "azure-sql", "geo-replication", "azure-monitor"]
---

How far behind is your geo secondary, really? If you run Azure SQL Database with geo replication, that question matters for failover decisions and recovery point expectations. Measuring the lag is now generally available in the Azure Portal.

The article points to the *replication_lag_seconds* metric in **Azure Monitor**. It tells you how long a secondary lags behind the primary database, so you can see synchronization delay as a metric instead of guessing. The feature is GA, and the metric is visible in the portal.

If you own a geo-replicated SQL estate, this is worth a few minutes to wire into your dashboards. [Dive into the full technical breakdown here](https://azure.microsoft.com/updates?id=583252)