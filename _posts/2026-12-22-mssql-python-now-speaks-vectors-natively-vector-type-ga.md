---
title: "mssql-python Now Speaks Vectors Natively: Vector Type GA"
date: 2026-12-22
categories: [News, Databases]
tags: [azure, sql-server, python, vector]
---

If your Python app stores embeddings in SQL Server, you have probably been shuffling them around as JSON strings. That changes now: **mssql-python 1.20.0** brings the SQL Server vector data type to general availability.

The release adds native support for the vector type, covering **float32 and float16 vectors**, **bulk copy** and **Arrow**. Python applications can read and write embeddings natively instead of as JSON strings, which gives them a cleaner foundation for building vector-based workloads on top of SQL Server.

If you work with embeddings in Python, this is worth a look. [Dive into the full technical breakdown here](https://azure.microsoft.com/updates?id=583697)