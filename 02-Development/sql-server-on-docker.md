# SQL On Docker Setup Guide

## Overview

This guide covers three common local development setup tasks:

| Section                                         | Purpose                                                                    |
| ----------------------------------------------- | -------------------------------------------------------------------------- |
| [SQL Server on Docker](#1-sql-server-on-docker) | Run a local SQL Server instance in a container without a full installation |

---

## Table of Contents

1. [SQL Server on Docker](#2-sql-server-on-docker)

---

## 1. SQL Server on Docker

Run a local SQL Server 2022 instance in a Docker container. This avoids a full SQL Server installation and makes it easy to reset or recreate the database.

### Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed and running
- Port `1433` available on your machine (default SQL Server port)

### Start the SQL Server Container

```powershell
# ✏️ CHANGE: Replace [SA PASSWORD HERE] with a strong password
# Password must meet SQL Server complexity requirements:
# at least 8 characters, with uppercase, lowercase, digit, and symbol
$sa_password = "[SA PASSWORD HERE]"

docker run `
  -e "ACCEPT_EULA=y" `
  -e "MSSQL_SA_PASSWORD=$sa_password" `
  -p 1433:1433 `
  -v sqlvolume:/var/opt/mssql `
  -d `
  --rm `
  --name mssql `
  mcr.microsoft.com/mssql/server:2022-latest
```

### What Each Flag Does

| Flag                          | Value          | Purpose                                                |
| ----------------------------- | -------------- | ------------------------------------------------------ |
| `-e ACCEPT_EULA`              | `y`            | Accepts the SQL Server license agreement (required)    |
| `-e MSSQL_SA_PASSWORD`        | `$sa_password` | Sets the SA account password                           |
| `-p 1433:1433`                | host:container | Maps SQL Server's port to your local machine           |
| `-v sqlvolume:/var/opt/mssql` | named volume   | Persists database files across container restarts      |
| `-d`                          | —              | Runs the container in the background (detached)        |
| `--rm`                        | —              | Automatically removes the container when it is stopped |
| `--name mssql`                | —              | Assigns a friendly name for easy reference             |

> ⚠️ **`--rm` flag warning:** The container is deleted when stopped. Your **data is preserved** in the `sqlvolume` Docker volume, but you must re-run the `docker run` command each time you want to start SQL Server again. If you want the container to persist between restarts (so you can use `docker start mssql`), remove the `--rm` flag.

> ✏️ **Version pinning:** `2022-latest` will pull the newest available image, which can change between pulls. For a reproducible environment, pin to a specific tag such as `mcr.microsoft.com/mssql/server:2022-CU12-ubuntu-22.04`.

### Useful Docker Commands

```powershell
# Check the container is running
docker ps

# View container logs (useful if SQL Server fails to start)
docker logs mssql

# Stop the container (will delete it due to --rm)
docker stop mssql

# Inspect the data volume
docker volume inspect sqlvolume
```

### Connection String

Use this connection string to connect from your app or a SQL client (e.g., Azure Data Studio, SSMS):

```
Server=localhost,1433;Database=GameStore;User Id=sa;Password=<your_password>;TrustServerCertificate=True
```

## Quick Reference

| Task                      | Command / Location                                          |
| ------------------------- | ----------------------------------------------------------- |
| Start SQL Server (Docker) | `docker run ... mcr.microsoft.com/mssql/server:2022-latest` |
| Stop SQL Server container | `docker stop mssql`                                         |
| View container logs       | `docker logs mssql`                                         |