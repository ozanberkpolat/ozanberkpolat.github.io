---
title: "An AI Skill That Migrates Your .NET App from System.Data.SqlClient to Microsoft.Data.SqlClient"
date: 2026-12-18
categories: [News, Databases]
tags: [azure, sqlclient, dotnet, ai-agents]
---

If your .NET apps still reference **System.Data.SqlClient**, or sit on an older **Microsoft.Data.SqlClient**, the migration just got a lot less manual. A new agent skill now handles the heavy lifting.

The skill is generally available and works with **GitHub Copilot, Claude Code, Codex, and Cursor**. It migrates applications from System.Data.SqlClient to Microsoft.Data.SqlClient, and it also upgrades older Microsoft.Data.SqlClient versions to the latest. It builds a baseline first, then maps release-note changes to your code, so the upgrade is guided rather than guesswork.

Worth a look if SqlClient upgrades have been sitting on your backlog. [Dive into the full technical breakdown here](https://azure.microsoft.com/updates?id=583435)