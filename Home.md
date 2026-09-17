Welcome to the Microsoft-DFS-Topology-and-Health-Reporting-Toolkit wiki!

# DFS Atlas Wiki

## 1. Overview

DFS Atlas is a two-stage PowerShell toolkit for creating an evidence-based view of DFS Namespace and DFS Replication topology, configuration, and health.

The collector runs locally on each assessed server and creates a portable ZIP package. The compiler runs offline and can process either one ZIP or a directory of ZIP packages. The output is a verbose HTML assessment accompanied by normalized CSV datasets, import diagnostics, a schema audit, and a SHA-256 report manifest.

## 2. Architecture

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Administrator
    participant Host as DFS Server
    participant Collector as Get-DfsAtlasAssessment
    participant DFSN as DFS Namespace
    participant DFSR as DFS Replication
    participant File as SMB and File System
    participant Zip as Evidence ZIP
    participant Compiler as New-DfsAtlasReport v2.0.1
    participant Report as HTML and CSV Package

    Admin->>Host: Start elevated Windows PowerShell 5.1
    Admin->>Collector: Run collector locally
    Collector->>DFSN: Discover roots, targets, folders, access, and settings
    DFSN-->>Collector: Namespace topology evidence
    Collector->>DFSR: Query groups, folders, members, connections, and schedules
    Collector->>DFSR: Query runtime state, events, diagnostics, and backlog
    DFSR-->>Collector: Replication topology and health evidence
    Collector->>File: Query shares, ACLs, volumes, and optional content sources
    File-->>Collector: File-service evidence
    Collector->>Zip: Write CSV, text, errors, README, and manifest
    Zip-->>Admin: Portable per-server evidence package
    Admin->>Compiler: Supply one ZIP or an input directory
    Compiler->>Zip: Extract and import each package
    Compiler->>Compiler: Normalize rows and audit schemas
    Compiler->>Report: Build dashboard, topology, health, and per-server sections
    Report-->>Admin: Self-contained HTML, consolidated CSVs, diagnostics, and ZIP
```

## 3. Design principles

### Local collection

The collector intentionally runs on the assessed server. It does not require WinRM, `Invoke-Command`, remote CIM sessions, or remote WMI. Local execution improves compatibility with older Windows Server environments and restrictive firewall policies.

### Read-only assessment

The toolkit is designed for evidence collection and reporting. It does not create, remove, or reconfigure DFS Namespace roots, DFS Replication groups, replicated folders, memberships, or connections.

The collector may request an immediate local DFSR Active Directory configuration poll through `dfsrdiag PollAD`. This asks the local DFSR service to reread configuration. It does not redesign or modify topology.

### Defensive evidence handling

Every collector dataset is optional from the compiler’s perspective. Missing, empty, placeholder, legacy, or malformed datasets are recorded in diagnostics. One incomplete dataset should not prevent the remaining report from being created.

## 4. Permissions

### Collector account

Recommended:

- Elevated 64-bit Windows PowerShell 5.1
- Membership in the local Administrators group on the assessed server
- Authenticated domain access
- Read access to visible DFS Namespace and DFS Replication configuration

Normally not required:

- Domain Admin
- Enterprise Admin
- Configuration Manager Full Administrator

Custom Active Directory or DFS delegation can restrict visibility. Any resulting access failure is captured in the evidence package.

### Backlog permissions and connectivity

`Get-DfsrBacklog` may require:

- RPC connectivity between DFSR partners
- DNS resolution
- Available partner services
- Suitable read and management access

Use `-SkipBacklog` when partner RPC is intentionally unavailable. Other local collection continues.

### Compiler account

The compiler requires only:

- Read access to input ZIP packages
- Write access to the output directory

The compiler does not contact the assessed servers.

## 5. Namespace data model

```mermaid
flowchart TD
    R[Namespace Root] --> RT[Root Target]
    R --> F[Namespace Folder]
    R --> SC[Namespace Server Configuration]
    F --> FT[Folder Target]
    F --> A[Explicit Namespace Access]
    FT --> S[SMB Share]
    S --> N[NTFS Path and ACL]
```

### Namespace datasets

- `10_DFSN_Roots.csv`
- `11_DFSN_RootTargets.csv`
- `12_DFSN_Server_Configuration.csv`
- `13_DFSN_Folders.csv`
- `14_DFSN_FolderTargets.csv`
- `15_DFSN_Folder_Access.csv`
- `16_DFSUTIL_PktInfo.txt`
- `17_DFSUTIL_DomainCache.txt`

The collector supplies an explicit wildcard path for namespace-folder discovery. This avoids the interactive `Path:` prompt produced by calling `Get-DfsnFolder` without a path.

## 6. Replication data model

```mermaid
flowchart LR
    RG[Replication Group] --> RF[Replicated Folder]
    RG --> MA[Member A]
    RG --> MB[Member B]
    RF --> MSA[Membership A]
    RF --> MSB[Membership B]
    MSA --> PA[Content Path A]
    MSB --> PB[Content Path B]
    MA --> CAB[Connection A to B]
    MB --> CBA[Connection B to A]
    CAB --> H[State, Events, Schedule, Backlog]
    CBA --> H
```

### Replication datasets

- `20_DFSR_Groups.csv`
- `21_DFSR_ReplicatedFolders.csv`
- `22_DFSR_Members.csv`
- `23_DFSR_Memberships.csv`
- `24_DFSR_Connections.csv`
- `25_DFSR_Current_State.csv`
- `26_DFSR_Events.csv`
- `26_DFSR_Connection_Schedules.csv`
- `27_DFSR_Group_Schedules.csv`
- `28_DFSR_Service_Configuration.csv`
- `29_DFSR_Delegation.csv`
- `30_DFSR_WMI_ReplicatedFolderInfo.csv`
- `31_DFSR_WMI_ConnectionInfo.csv`
- `32_DFSR_Performance_Counters.csv`
- `33_DFSR_Event_Log_Configuration.csv`
- `34_DFSRDIAG_DumpAdCfg.txt`
- `35_DFSRDIAG_PollAD.txt`
- `36_DFSR_Partner_Connectivity.csv`
- `37_DFSR_Backlog_Summary.csv`

## 7. Collector operation

### Basic collection

```powershell
.\Get-DfsAtlasAssessment_v1_1_0.ps1
```

### Retain the uncompressed folder

```powershell
.\Get-DfsAtlasAssessment_v1_1_0.ps1 `
    -KeepUncompressedFolder
```

### Skip backlog testing

```powershell
.\Get-DfsAtlasAssessment_v1_1_0.ps1 `
    -KeepUncompressedFolder `
    -SkipBacklog
```

### Include representative hashes

```powershell
.\Get-DfsAtlasAssessment_v1_1_0.ps1 `
    -IncludeFileSampleHashes `
    -MaxSampleFilesPerSource 50
```

### Collector package

```text
<SERVER>_DfsAtlasRawAssessment_<TIMESTAMP>.zip
```

## 8. Compiler operation

### Single ZIP

```powershell
.\New-DfsAtlasReport_v2_0_1.ps1 `
    -InputPath 'C:\DFSAtlas\Input\SERVER_DfsAtlasRawAssessment_20260917_170000.zip' `
    -OutputPath 'C:\DFSAtlas\Reports' `
    -Organization 'Your Organization' `
    -PreparedBy 'Infrastructure Engineering'
```

### Directory of ZIP packages

```powershell
.\New-DfsAtlasReport_v2_0_1.ps1 `
    -InputPath 'C:\DFSAtlas\Input' `
    -OutputPath 'C:\DFSAtlas\Reports' `
    -Organization 'Your Organization' `
    -PreparedBy 'Infrastructure Engineering'
```

### Optional event-row limit

```powershell
.\New-DfsAtlasReport_v2_0_1.ps1 `
    -InputPath 'C:\DFSAtlas\Input' `
    -OutputPath 'C:\DFSAtlas\Reports' `
    -MaximumEventRows 2000
```

## 9. Compiler data flow

```mermaid
flowchart TD
    A[InputPath] --> B{File or directory?}
    B -- ZIP --> C[Process one package]
    B -- Directory --> D[Discover supported ZIP names]
    D --> E[Process every package]
    C --> F[Extract to temporary workspace]
    E --> F
    F --> G[Import current or legacy CSV filename]
    G --> H[Tag each row with source server]
    H --> I[Normalize null, scalar, array, and placeholder rows]
    I --> J[Build schema audit]
    I --> K[Build import diagnostics]
    I --> L[Build server summaries and findings]
    L --> M[Build HTML report]
    J --> M
    K --> M
    M --> N[Write consolidated CSVs]
    N --> O[Create SHA-256 manifest]
    O --> P[Create report ZIP]
```

## 10. Report sections

### Executive summary

- Evidence-package count
- Server count
- Healthy versus Review status
- Replication-group count
- Connection count
- DFSR Error and Critical events
- Warning events
- Backlog-query failures

### Health and comparison

- Per-server role indicators
- Roots, groups, memberships, and connections
- Event counts
- Displayed backlog
- Content-source count
- Collection errors
- Connection-count bar chart

### Logical topology

Connections are grouped by replication group and displayed as:

```text
Source Server → Destination Server
Enabled=<value>; State=<value>
```

The topology uses green, red, or gray directional indicators for normal, disabled, or other states.

### Consolidated Namespace

- Roots
- Root targets
- Folders
- Folder targets
- Access entries

### Consolidated Replication

- Groups and replicated folders
- Memberships and content paths
- Connections
- Backlog results
- DFSR events

### Diagnostics

- Findings
- Schema audit
- Import diagnostics

### Per-server detail

Every server receives a dedicated section containing:

- Status cards
- System baseline
- Volumes
- Core services
- Namespace configuration
- Replication configuration
- Runtime health
- Backlog
- DFSR events
- SMB shares
- Optional content sources
- Collection errors

## 11. Diagnostics and schema handling

### `ImportDiagnostics.csv`

Records every dataset lookup and import attempt:

- Server
- Dataset
- Source file
- Status
- Row count
- Message

Possible statuses:

- `Imported`
- `Not present`
- `Failed`

### `SchemaAudit.csv`

Shows whether usable rows contain the fields needed for core assessments:

- Dataset
- Row count
- Status
- Missing properties
- Available properties

A missing optional dataset does not stop report generation.

## 12. Health interpretation

### Healthy

No defined evidence condition was found that required review.

### Review

One or more of these conditions was recorded:

- Dfs or DFSR service not running
- DFSR Error or Critical event
- Failed backlog query
- Collection error

Review status is conservative. A failed backlog query can result from RPC, firewall, DNS, permissions, partner availability, or topology state. Review the error detail before concluding replication is unhealthy.

## 13. Backlog interpretation

A backlog represents pending updates. A nonzero displayed count does not automatically indicate a fault. Evaluate:

- Replication schedule
- Rate of change
- Partner availability
- Network conditions
- Maintenance activity
- Whether the backlog is shrinking

The cmdlet may display a limited number of item records. Use the detailed error and diagnostic evidence when a complete count is required.

## 14. Pre-change and post-change process

```mermaid
flowchart TD
    A[Collect pre-change evidence] --> B[Compile baseline report]
    B --> C[Review topology, health, diagnostics, and findings]
    C --> D{Ready to proceed?}
    D -- No --> E[Remediate or approve exception]
    E --> C
    D -- Yes --> F[Perform approved change]
    F --> G[Collect post-change evidence]
    G --> H[Compile post-change report]
    H --> I[Compare topology, state, events, backlog, shares, and ACLs]
    I --> J{Expected state restored?}
    J -- No --> K[Investigate or invoke rollback]
    J -- Yes --> L[Complete observation period]
    L --> M[Close change]
```

## 15. Known limitations

- Local collection avoids WinRM but cannot remove RPC requirements for partner backlog queries.
- Ping can be blocked by firewall policy and is informational only.
- Namespace and replication visibility depends on domain read access and custom delegation.
- Available WMI classes and performance counters vary by installed features and server state.
- Recursive content-source inventory and hashing can take longer on large repositories.
- The compiler describes available evidence and does not replace system-owner validation or a tested recovery procedure.

## 16. Repository layout

```text
DFS-Atlas/
├── Get-DfsAtlasAssessment_v1_1_0.ps1
├── New-DfsAtlasReport_v2_0_1.ps1
├── README.md
├── Wiki.md
├── LICENSE
└── examples/
```

## 17. Release notes

### Compiler 2.0.1

- Rebuilt compiler architecture
- Single-ZIP and directory input
- Current and legacy filename support
- Safe field access for inconsistent CSV schemas
- Null, scalar, array, and placeholder normalization
- Optional dataset tolerance
- Import diagnostics and schema audit
- Executive dashboard and charts
- Reliable grouped logical topology
- Detailed per-server reporting
- Empty diagnostics collection binding support

### Collector 1.1.0

- Complete noninteractive namespace discovery
- Expanded DFSN topology and access
- Expanded DFSR topology, configuration, schedules, delegation, diagnostics, runtime state, events, partner observations, and backlog data
- SMB, permission, content-source, system, error, and integrity evidence

