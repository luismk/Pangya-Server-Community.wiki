# Database & ODBC Setup

[← Home](Home) | [PangyaAPI](PangyaAPI)

---

## Connection Configuration

The database connection is configured in the `server.ini` of each server under `[NORMAL_DB]`:

```ini
[NORMAL_DB]
DBENGINE  =  MSSQL
DBIP      =  pangya
DBNAME    =  pangya
DBUSER    =  pangya
DBPASS    =  pangya
DBPORT    =  1433
DBLOG     =  1
```

| Parameter | Description | Example |
|-----------|-------------|---------|
| DBENGINE | Database engine (`MSSQL`, `MYSQL`) | `MSSQL` |
| DBIP | **ODBC DSN name** or server hostname | `pangya` |
| DBNAME | Database name | `pangya` |
| DBUSER | Database user | `pangya` |
| DBPASS | User password | `pangya` |
| DBPORT | Port (default MSSQL: 1433) | `1433` |
| DBLOG | Enable command logging (1=YES) | `1` |

> ⚠️ For MSSQL via ODBC, `DBIP` must match the **System DSN name** created in Windows. See the setup guide below.

---

## ODBC System DSN Setup

All servers connect to SQL Server through a **System DSN** named `pangya`.

### Prerequisites

- Windows 10/11 or Windows Server 2016+
- Microsoft SQL Server 2016+ installed and running
- ODBC Driver 17 for SQL Server (recommended)
- Administrator permission to create System DSN

### Step 1 — Open ODBC Administrator

Press `Win + R`, type `odbcad32.exe`, press Enter.

> ⚠️ Use the correct bitness:
> - **64-bit build:** `C:\Windows\System32\odbcad32.exe`
> - **32-bit build:** `C:\Windows\SysWOW64\odbcad32.exe`

### Step 2 — Create System DSN

1. Click the **System DSN** tab.
2. Click **Add**.
3. Select **ODBC Driver 17 for SQL Server**.
4. Click **Finish**.

### Step 3 — Configure

| Field | Value | Note |
|-------|-------|------|
| Name | `pangya` | Must match `DBIP` in `server.ini` |
| Description | Pangya Database | Optional |
| Server | `(local)` or `127.0.0.1\SQLEXPRESS` | Your SQL Server address |

### Step 4 — Authentication

- Select: **SQL Server Authentication using login ID and password entered by the user.**
- Login ID: `pangya`
- Password: `pangya`
- ✅ Check: *Connect to SQL Server to obtain default settings*

### Step 5 — Default Database

- ✅ Check: *Change the default database to:* → select `pangya`
- Keep all other options at defaults.

### Step 6 — Test

- Click through to **Finish**.
- Click **Test Data Source**.
- ✅ Expected: `TESTS COMPLETED SUCCESSFULLY!`

---

## Installing ODBC Driver 17

If the driver is not installed:

👉 https://docs.microsoft.com/en-us/sql/connect/odbc/download-odbc-driver-for-sql-server

---

## Command Log

The `call_db_cmd_st` class records executed commands in `call_db_cmd.log`. This prevents redundant console log output — only the first execution of each command is logged.

---

**Next:** [Configuration](Configuration)
