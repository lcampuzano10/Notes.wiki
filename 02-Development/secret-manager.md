# Secret Manager Setup Guide

## Overview

This guide covers three common local development setup tasks:

| Section | Purpose |
|---|---|
| [Secret Manager](#1-secret-manager) | Store connection strings and sensitive config outside of source control |

---

## Table of Contents

1. [Secret Manager](#1-secret-manager)

---

## 1. Secret Manager

The .NET Secret Manager stores sensitive configuration values (such as connection strings and API keys) **outside of your project directory**, so they are never accidentally committed to source control.

> **Scope:** Secrets are stored per-project (keyed by the project's `UserSecretsId` in the `.csproj` file) and are only available on the local machine. They are not shared with other developers.

### Step 1 — Initialize the Secret Manager

Navigate to your **project directory** (not the solution directory) and run:

```powershell
dotnet user-secrets init
```

This adds a `<UserSecretsId>` entry to your `.csproj` file. Secrets are stored once created at:

- **Windows:** `%APPDATA%\Microsoft\UserSecrets\<UserSecretsId>\secrets.json`
- **macOS/Linux:** `~/.microsoft/usersecrets/<UserSecretsId>/secrets.json`

### Step 2 — Set the Connection String Secret

```powershell
# ✏️ CHANGE: Replace [SA PASSWORD HERE] with your actual SQL Server SA password
$sa_password = "[SA PASSWORD HERE]"

# ✏️ CHANGE: Update the key name and connection string to match your project
dotnet user-secrets set "ConnectionStrings:GameStoreContext" "Server=localhost;Database=GameStore;User Id=sa;Password=$sa_password;TrustServerCertificate=True"
```

> **Secret key format:** `ConnectionStrings:<DbContextName>` maps directly to the `ConnectionStrings` section in `appsettings.json`. The app reads the secret transparently — no code change is needed.

### Step 3 — Verify the Secret Was Stored

```powershell
dotnet user-secrets list
```

Expected output:

```
ConnectionStrings:GameStoreContext = Server=localhost;Database=GameStore;User Id=sa;Password=...
```

### Removing a Secret

```powershell
# Remove a single secret
dotnet user-secrets remove "ConnectionStrings:GameStoreContext"

# Remove all secrets for the current project
dotnet user-secrets clear
```

## Quick Reference

| Task                      | Command / Location                                          |
| ------------------------- | ----------------------------------------------------------- |
| Init Secret Manager       | `dotnet user-secrets init` (run in project dir)             |
| Set a secret              | `dotnet user-secrets set "Key" "Value"`                     |
| List secrets              | `dotnet user-secrets list`                                  |
| Remove a secret           | `dotnet user-secrets remove "Key"`                          |