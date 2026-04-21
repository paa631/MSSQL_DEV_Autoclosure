# DEV MSSQL Incident Auto-Close Script — Workflow Documentation

**Script Purpose:**  
Automatically resolves active DEV MSSQL incidents in ServiceNow (via SIMDataHub) when the corresponding Opsview monitoring alert has been cleared (status = OK).

**Last Updated:** April 17, 2026  
**Target Incidents:** Development environment MSSQL incidents only  
**Assignment Group:** UK Database Support L1

---

## Overview

The script runs on a schedule and performs the following high-level steps:

1. Queries SIMDataHub for active, unresolved **DEV MSSQL** incidents.
2. For each incident, parses the description to identify the **Opsview host** and **service**.
3. Queries the **Opsview API** (Staging) to get the current alert state.
4. If the alert is **cleared (OK)**, it automatically resolves the incident using `Resolve-Incident`.
5. All actions are written to a **timestamped log file**.

---

## Workflow Diagram

```mermaid
flowchart TD
    A([Script Start]) --> B[Set TLS 1.2 Protocol]
    B --> C[Create Log Directory\nC:/Temp/Angel/logs\nGenerate timestamped log file]
    C --> D[Import Modules\nSqlServer\nTS-MSSQL-PATCH]
    D --> E[Query SIMDataHub DB\nFetch Active DEV MSSQL Incidents\nAssignment Group: UK Database Support L1\nDescription LIKE MSSQL AND Development\nState NOT IN 6 or 7]
    E --> F[Log: Fetched N DEV Incidents]
    F --> G{More\nIncidents\nto Process?}
    G -- No --> Z([Script Completed])
    G -- Yes --> H[Get Next Incident\nLog Incident Number & Description]
    H --> I[Split Description by colon\nExtract Host = parts 0\nExtract Service = parts last\nDetermine Environment]
    I --> J{Valid Format?\nparts.Count >= 2}
    J -- No --> K[Log: Invalid Format\nSkip Incident]
    K --> G
    J -- Yes --> L{Environment\n= Stage?}
    L -- No --> M[Log: Skipping\nNot a Development Incident]
    M --> G
    L -- Yes --> N[Call Get-OpsviewServiceStatus\nHostname / ServiceName / Stage]
    N --> O[Query DBAV2 DB\nRetrieve Opsview Access Token\nfor Environment]
    O --> P[Build API URL\nsky-staging.cloud.opsview.com\n/rest/status/service\n?hs=Hostname::ServiceName]
    P --> Q[HTTP GET\nwith x-opsview-token\nand x-opsview-username headers]
    Q --> R{API Call\nSuccessful?}
    R -- Exception --> S[Log Opsview Error\nReturn null]
    S --> T
    R -- Success --> T{Service State\n= OK / ok / up?}
    T -- No or null --> U[Log: Skipped\nAlert Not Cleared]
    U --> G
    T -- Yes --> V[Call Resolve-Incident\nIncidentNumber\nResolution: Auto closed - Opsview alert cleared]
    V --> W{Resolve\nResponse\nnot null?}
    W -- Yes --> X[Log: SUCCESS\nIncident Closed]
    W -- No --> Y[Log: FAILED\nCould Not Close]
    X --> G
    Y --> G

    style A fill:#2e7d32,color:#fff
    style Z fill:#2e7d32,color:#fff
    style K fill:#b71c1c,color:#fff
    style M fill:#e65100,color:#fff
    style S fill:#b71c1c,color:#fff
    style U fill:#e65100,color:#fff
    style Y fill:#b71c1c,color:#fff
    style X fill:#1565c0,color:#fff
    style V fill:#1565c0,color:#fff
```

---

## Step-by-Step Description

### 1. Initialisation
| Step | Detail |
|------|--------|
| TLS Protocol | Forces TLS 1.2 for all web requests |
| Log Directory | `C:\Temp\Angel\logs` — created if not present |
| Log File | `AutoClose_<yyyyMMdd_HHmmss>.log` — unique per run |
| Modules | `SqlServer` (DB queries), `TS-MSSQL-PATCH` (incident management) |

---

### 2. Incident Query (SIMDataHub)
**Database:** `WPLIS238.bskyb.com\SIMDH1P,1428` → `AllUsers_SIMDataHub_001`  
**Table:** `[dbo].[~incident]`

**Filters applied:**
- `dv_assignment_group = 'UK Database Support L1'`
- `active = 1`
- `state NOT IN (6, 7)` — excludes already resolved/cancelled
- `dv_short_description LIKE '%MSSQL%'`
- `dv_short_description LIKE '%Development%'` ← **DEV only safety filter**

---

### 3. Per-Incident Processing

#### 3a. Description Parsing
The `dv_short_description` is expected in the format:
```
<Hostname> : <additional info> : <ServiceName>
```
- **Host** = `parts[0]` (first segment)
- **Service** = `parts[-1]` (last segment)
- If fewer than 2 parts → **skip** with log entry

#### 3b. Environment Mapping
| Description Contains | Mapped Environment |
|----------------------|--------------------|
| `Development`        | `Stage`            |
| *(anything else)*    | `Prod`             |

> **Safety Check:** If environment is not `Stage`, the incident is skipped. This prevents accidental closure of Production incidents.

---

### 4. Opsview Status Check (`Get-OpsviewServiceStatus`)

| Step | Detail |
|------|--------|
| Token Source | `DBAV2` DB → `[dbo].[OPSView_connect]` filtered by environment |
| Stage API URL | `https://sky-staging.cloud.opsview.com/rest/status/service` |
| Prod API URL | `https://sky.cloud.opsview.com/rest/status/service` *(not used for DEV incidents)* |
| Query Param | `?hs=<Hostname>::<ServiceName>` |
| Auth Headers | `x-opsview-token`, `x-opsview-username: dbsupport_api` |
| Return Value | `state` from `response.list.services[0]` or `null` on error |

---

### 5. Auto-Close Decision

```
IF status IN ("OK", "ok", "up")
    → Call Resolve-Incident
    → Log SUCCESS or FAILED based on response
ELSE
    → Log "Skipped - Not healthy"
    → Leave incident open
```

**Resolution detail set on close:**  
`"Auto closed - Opsview alert cleared"`

---

## Log File

Location: `C:\Temp\Angel\logs\AutoClose_<timestamp>.log`

**Sample log output:**
```
2026-04-17 09:00:01 :: Script Started
2026-04-17 09:00:02 :: Fetched 3 DEV incidents
2026-04-17 09:00:02 :: -------------------------------------
2026-04-17 09:00:02 :: Processing Incident: INC0012345
2026-04-17 09:00:02 :: Description: myhost.bskyb.com : MSSQL Development : SQL Server Agent
2026-04-17 09:00:02 :: Host: myhost.bskyb.com
2026-04-17 09:00:02 :: Service: SQL Server Agent
2026-04-17 09:00:02 :: Environment: Stage
2026-04-17 09:00:03 :: Opsview Status: OK
2026-04-17 09:00:04 :: SUCCESS: Closed INC0012345
2026-04-17 09:00:05 :: Script Completed
```

---

## Key Safety Controls

| Control | Purpose |
|---------|---------|
| `LIKE '%Development%'` filter in SQL | Ensures only DEV incidents are fetched |
| `if ($env -ne "Stage")` check per incident | Secondary guard — skips any non-Stage incident |
| Opsview status must be `OK/ok/up` | Incident only closed if monitoring confirms recovery |
| Null response check on `Resolve-Incident` | Detects silent failures when closing |
| Try/catch on Opsview call | Prevents a single API failure from stopping the entire run |

---

## Dependencies

| Component | Detail |
|-----------|--------|
| PowerShell Module | `SqlServer` |
| PowerShell Module | `TS-MSSQL-PATCH` (provides `Resolve-Incident`) |
| SIMDataHub DB | `WPLIS238.bskyb.com\SIMDH1P,1428` |
| DBAV2 DB | `wp009436.bskyb.com,1428` (Opsview token store) |
| Opsview (Stage) | `https://sky-staging.cloud.opsview.com` |
| Opsview (Prod) | `https://sky.cloud.opsview.com` *(referenced but not used for DEV)* |
