# OPSORA --- AI SRE & Database Operations Platform

**Unified observability, AI-assisted investigation, incident management,
and controlled automation in one platform.**

OPSORA is an integrated platform concept for monitoring databases,
infrastructure, messaging systems, and applications; correlating
operational signals; assisting engineers with incident investigation;
and coordinating approved remediation.

The initial deployment is designed as an **all-in-one management
server** running on Ubuntu Server 24.04 LTS with Docker Compose.
Production databases and infrastructure can remain on separate machines
and connect to OPSORA over secured network connections.
# OPSORA — AI SRE & Database Operations Platform

![OPSORA All-in-One Architecture](./OPSORA%20All-in-One%20AI%20SRE%20Architecture.png)

> **Deployment note:** An all-in-one server is a practical starting
> point for a lab, proof of concept, or initial deployment. It is a
> single point of failure and should not be treated as a highly
> available production control plane without additional redundancy,
> backups, and recovery procedures.

------------------------------------------------------------------------

## 1. Project goals

OPSORA aims to provide a common operational workflow for:

-   Database monitoring and performance investigation.
-   Infrastructure and application observability.
-   Alert correlation and incident management.
-   AI-assisted diagnosis and root-cause analysis (RCA).
-   Human-approved operational remediation.
-   Verification, audit history, and operational learning.
-   Multi-database and distributed-system operations.

The platform is intended to assist DBAs, SREs, infrastructure engineers,
and operations teams. AI recommendations must be validated by an
authorised engineer before production changes are made.

## 2. High-level architecture

``` mermaid
flowchart TB
    subgraph EXT["Monitored production and remote systems"]
        DB["Databases<br/>PostgreSQL · MySQL/MariaDB<br/>SQL Server · ClickHouse"]
        STREAM["Streaming and CDC<br/>Kafka · Debezium · Kafka Connect"]
        INFRA["Infrastructure<br/>Linux · VMware · Proxmox<br/>Network · Storage"]
        CLOUD["Containers and cloud<br/>Docker · Kubernetes · AWS · Azure"]
        APP["Applications<br/>Web · APIs · Nginx · Node.js"]
    end

    subgraph OPSORA["OPSORA all-in-one management server"]
        subgraph COLLECT["1. Collect and ingest"]
            ALLOY["Grafana Alloy"]
            EXP["Exporters and integrations"]
            PGEDGE_COL["pgEdge Workbench Collector"]
        end

        subgraph OBS["2. Observe and store"]
            PROM["Prometheus<br/>Metrics and rules"]
            OO["OpenObserve<br/>Logs and events"]
            GRAF["Grafana<br/>Dashboards"]
            AM["Alertmanager<br/>Alert routing"]
        end

        subgraph AI["3. AI intelligence"]
            PGEDGE["pgEdge AI DBA Workbench<br/>PostgreSQL-focused intelligence"]
            HOLMES["HolmesGPT<br/>AI SRE investigation"]
            LLM["Ollama or cloud LLM"]
            RAG["pgvector + RAG<br/>Knowledge and runbooks"]
        end

        subgraph OPS["4. Operate and automate"]
            KEEP["Keep<br/>Incident management"]
            ENGINE["OPSORA Engine / API<br/>Correlation · policy · orchestration"]
            APPROVE["DBA / SRE approval"]
            ANSIBLE["Ansible"]
            SEM["Semaphore"]
            BAO["OpenBao<br/>Secrets and credentials"]
        end

        CORE["Platform services<br/>PostgreSQL + pgvector · Redis<br/>Nginx · Docker Compose · storage"]
    end

    DB --> ALLOY
    STREAM --> ALLOY
    INFRA --> ALLOY
    CLOUD --> ALLOY
    APP --> ALLOY
    DB --> EXP
    DB --> PGEDGE_COL
    ALLOY --> PROM
    ALLOY --> OO
    EXP --> PROM
    PGEDGE_COL --> PGEDGE
    PROM --> GRAF
    OO --> GRAF
    PROM --> AM
    AM --> KEEP
    PGEDGE --> ENGINE
    HOLMES <--> PROM
    HOLMES <--> OO
    LLM <--> HOLMES
    RAG <--> HOLMES
    AM --> ENGINE
    KEEP <--> ENGINE
    ENGINE --> HOLMES
    ENGINE --> APPROVE
    APPROVE --> SEM
    SEM --> ANSIBLE
    BAO --> SEM
    ANSIBLE --> EXT
    EXT --> PROM
    CORE --- ENGINE
```

The diagram is a logical view. Actual connectors, APIs, authentication
methods, and data flows must be validated against the versions selected
for deployment.

## 3. Main architecture layers

### 3.1 Monitored systems

OPSORA can be extended to observe:

  -----------------------------------------------------------------------
  Category                            Examples
  ----------------------------------- -----------------------------------
  Relational databases                PostgreSQL, MySQL, MariaDB,
                                      Microsoft SQL Server

  Analytics databases                 ClickHouse

  Streaming and CDC                   Apache Kafka, Debezium, Kafka
                                      Connect

  Operating systems                   Linux servers

  Virtualisation                      VMware, Proxmox

  Containers and orchestration        Docker, Kubernetes

  Cloud                               AWS, Microsoft Azure

  Applications                        Web applications, APIs, Nginx,
                                      Node.js

  Network and storage                 Network devices, storage, CPU,
                                      memory, disk
  -----------------------------------------------------------------------

Monitoring agents and exporters should be deployed on the monitored
systems where appropriate. OPSORA should not require all production
workloads to run on the management server.

### 3.2 Collection and ingestion

**Grafana Alloy** is the telemetry collection and forwarding layer. It
can collect and forward supported metrics, logs, and other telemetry.

**Exporters and integrations** expose metrics from monitored services.
Examples include:

-   `postgres_exporter`
-   `mysqld_exporter`
-   `mssql_exporter`
-   `clickhouse_exporter`
-   Node/system exporters
-   Kafka exporters and supported integrations

**pgEdge AI DBA Workbench Collector** supplies PostgreSQL-focused
monitoring data to the pgEdge Workbench. Its collector and probe
requirements should be configured according to the official
documentation for the selected release.

Avoid collecting the same telemetry multiple times without a clear
reason. Define ownership for each metric and log pipeline.

### 3.3 Observability and storage

  -----------------------------------------------------------------------
  Component                           Responsibility
  ----------------------------------- -----------------------------------
  Prometheus                          Time-series metrics, scraping, and
                                      alert rules

  OpenObserve                         Logs, events, and observability
                                      data

  Grafana                             Dashboards and visualisation

  Alertmanager                        Grouping, routing, silencing, and
                                      notification of Prometheus alerts
  -----------------------------------------------------------------------

Prometheus and OpenObserve have different data models and roles.
Retention, storage sizing, and backup policies should be defined
separately.

### 3.4 AI intelligence

#### pgEdge AI DBA Workbench

A PostgreSQL-focused subsystem for database monitoring and AI-assisted
investigation. Its capabilities and available integrations depend on the
Workbench release and configuration.

It is intended to complement OPSORA, not replace the central OPSORA
incident and automation workflow.

#### HolmesGPT

An AI SRE investigation tool that can use configured observability and
infrastructure integrations to investigate incidents and provide
diagnostic findings.

#### Ollama or cloud LLM

Provides the language model used by AI workflows. Ollama can run
supported models locally; cloud model services can be used where policy
and data-handling requirements permit.

#### pgvector and RAG

A knowledge retrieval layer for approved operational material, such as:

-   Database runbooks.
-   Incident records and postmortems.
-   Internal architecture documentation.
-   Approved troubleshooting procedures.
-   Platform-specific operational standards.

Retrieved material should be treated as context, not as authority to
execute commands.

### 3.5 Incident management and automation

  -----------------------------------------------------------------------
  Component                           Responsibility
  ----------------------------------- -----------------------------------
  OPSORA Engine / API                 Central orchestration, policy,
                                      correlation, and integration

  Keep                                Incident lifecycle and incident
                                      management

  Ansible                             Repeatable infrastructure and
                                      operational automation

  Semaphore                           Web-based management and execution
                                      of Ansible tasks

  OpenBao                             Secrets and credentials management
  -----------------------------------------------------------------------

The OPSORA Engine is a planned integration layer. Its API, event model,
policy engine, and user interface need to be implemented; they should
not be assumed to exist merely because the component appears in the
architecture.

## 4. End-to-end operational workflow

``` mermaid
flowchart TD
    A["Collect metrics, logs and events"] --> B["Detect alert or anomaly"]
    B --> C["Correlate signals and create/update incident"]
    C --> D["AI investigation and diagnostic analysis"]
    D --> E["RCA findings and recommended actions"]
    E --> F{"Authorised engineer approves?"}
    F -- "No" --> G["Reject, defer, or request more evidence"]
    G --> H["Record decision and incident notes"]
    F -- "Yes" --> I["Run approved automation"]
    I --> J["Verify service and database health"]
    J --> K{"Issue resolved?"}
    K -- "No" --> D
    K -- "Yes" --> L["Close incident and record audit trail"]
    L --> M["Update runbooks and knowledge base"]
```

1.  **Collect:** gather metrics, logs, and events from monitored
    systems.
2.  **Detect:** identify threshold breaches, alerts, or unusual
    behaviour.
3.  **Correlate:** group related signals and create or update an
    incident.
4.  **Investigate:** use AI tools to examine available telemetry and
    operational context.
5.  **Recommend:** produce evidence, likely causes, and proposed next
    steps.
6.  **Approve:** an authorised DBA or SRE reviews the proposed action.
7.  **Remediate:** run an approved, scoped automation job.
8.  **Verify:** check whether the issue has been resolved and whether
    service health has recovered.
9.  **Learn:** preserve the incident outcome, audit record, and useful
    runbook updates.

## 5. Example use cases

### Slow PostgreSQL query

-   Prometheus and PostgreSQL integrations expose query and server
    metrics.
-   Logs and database diagnostics provide additional context.
-   The AI investigation layer reviews the available evidence.
-   It may recommend checking an execution plan, index usage, locks, or
    configuration.
-   A DBA validates the recommendation and approves any change.
-   An approved job is executed and the result is verified.

### Replication lag

-   Monitoring detects increasing replication lag.
-   The incident is correlated with database and host metrics.
-   AI helps investigate WAL generation, network conditions, standby
    activity, and relevant logs.
-   The DBA decides on corrective action.
-   Monitoring verifies recovery.

### Infrastructure resource pressure

-   Host metrics show CPU, memory, disk, or network pressure.
-   Logs and related service metrics are correlated.
-   AI suggests likely causes and diagnostic commands.
-   The SRE approves any remediation job.
-   OPSORA verifies the outcome.

### Kafka or CDC incident

-   Kafka and connector metrics are collected through supported
    integrations.
-   Alerts identify broker, consumer, or connector issues.
-   AI investigates relevant telemetry and logs.
-   The operator reviews recommendations before restarting connectors,
    changing configuration, or performing recovery actions.

## 6. All-in-one server deployment

### Suggested starting specification

The following is a planning baseline for a combined monitoring and AI
management server, not a vendor-certified minimum.

  Resource                                     Suggested starting point
  ------------------ --------------------------------------------------
  Operating system                              Ubuntu Server 24.04 LTS
  CPU                  24 physical or equivalent high-performance cores
  Memory                                                     128 GB RAM
  Storage                                          2 TB enterprise NVMe
  Network               10 Gbps preferred; 1 Gbps minimum for many labs
  Deployment                           Docker Engine and Docker Compose
  Reverse proxy                                          Nginx with TLS
  AI inference                 Local Ollama model or approved cloud LLM

For larger telemetry volumes, longer retention, many monitored
instances, or local LLM inference, plan additional memory, storage, CPU,
and possibly GPU capacity. Size the server from measured ingestion rates
and workload tests.

### Suggested service placement

``` text
opsora-server/
├── compose/
│   ├── compose.yaml
│   ├── observability/
│   ├── ai/
│   ├── incidents/
│   └── automation/
├── config/
│   ├── alloy/
│   ├── prometheus/
│   ├── alertmanager/
│   ├── openobserve/
│   ├── grafana/
│   ├── holmes/
│   └── nginx/
├── runbooks/
├── scripts/
├── backups/
└── README.md
```

This is a suggested repository layout. It does not imply that every
service has already been installed or configured.

## 7. Security and operational safeguards

Security must be part of the initial deployment.

-   Use TLS for browser access and service-to-service connections where
    supported.
-   Do not expose database, Redis, Prometheus, or internal management
    ports publicly without a specific need and access controls.
-   Store credentials in OpenBao or another approved secrets manager; do
    not commit secrets to Git.
-   Use dedicated, least-privilege accounts for each monitored database.
-   Prefer read-only credentials for monitoring and AI investigation.
-   Restrict AI tools to approved data sources and operations.
-   Require human approval for production changes, failovers,
    destructive SQL, and service restarts.
-   Use allowlisted, version-controlled automation playbooks.
-   Record who approved and executed each operational action.
-   Back up configuration, incident data, knowledge-base data, and
    persistent service volumes.
-   Test restore and disaster-recovery procedures.
-   Keep the management plane isolated from untrusted networks.

**Never give an AI agent unrestricted production shell access or
unrestricted database write privileges.**

## 8. Availability, backup, and recovery

An all-in-one deployment concentrates many services on one host. Protect
it with:

-   Regular configuration and data backups.
-   Off-server or off-site backup copies.
-   Tested restoration procedures.
-   Monitoring of the OPSORA host itself.
-   Documented recovery order and service dependencies.
-   Version-pinned container images and controlled upgrades.
-   A documented fallback process for manual incident response.

For a high-availability production platform, evolve toward separate
nodes for the observability data plane, AI workloads, and orchestration
services. Add redundant storage, database replication, and load-balanced
access as required.

## 9. Implementation roadmap

  -----------------------------------------------------------------------
  Phase                               Work
  ----------------------------------- -----------------------------------
  1\. Foundation                      Ubuntu, Docker, Nginx, TLS,
                                      storage, secrets

  2\. Core data services              PostgreSQL, pgvector, Redis

  3\. Observability                   Alloy, Prometheus, OpenObserve,
                                      Grafana, Alertmanager

  4\. PostgreSQL intelligence         Install and integrate pgEdge AI DBA
                                      Workbench

  5\. AI investigation                Configure HolmesGPT and an approved
                                      LLM

  6\. Knowledge                       Add pgvector-backed RAG and
                                      reviewed runbooks

  7\. Incident management             Integrate Keep and define incident
                                      workflows

  8\. Automation                      Configure Ansible, Semaphore, and
                                      approval policies

  9\. OPSORA application              Build the central portal, API,
                                      RBAC, audit, and orchestration

  10\. Expansion                      Add MySQL, SQL Server, ClickHouse,
                                      Kafka, CDC, cloud, and Kubernetes
                                      integrations
  -----------------------------------------------------------------------

Implement one phase at a time. Validate service health, authentication,
backups, and data flow before proceeding.

## 10. Project principles

1.  **Observe before acting:** establish reliable telemetry before
    enabling remediation.
2.  **Evidence before diagnosis:** AI findings should reference the
    metrics, logs, and facts used.
3.  **Human approval before production change:** automation must follow
    explicit policies.
4.  **Verify every action:** a successful job does not automatically
    mean the incident is resolved.
5.  **Keep integrations modular:** individual tools should be
    replaceable without redesigning the whole platform.
6.  **Protect operational data:** apply access controls, retention
    policies, and data minimisation.
7.  **Design for growth:** begin with one server, but keep a path to
    distributed and highly available deployment.

## 11. Useful upstream projects

Check each project's official documentation for current releases,
supported platforms, installation requirements, licensing, and
integration status before deployment.

-   [pgEdge AI DBA
    Workbench](https://github.com/pgEdge/ai-dba-workbench)
-   [pgEdge](https://www.pgedge.com/)
-   [HolmesGPT](https://github.com/robusta-dev/holmesgpt)
-   [Grafana Alloy](https://grafana.com/docs/alloy/)
-   [Prometheus](https://prometheus.io/docs/)
-   [OpenObserve](https://openobserve.ai/docs/)
-   [Grafana](https://grafana.com/docs/grafana/latest/)
-   [Alertmanager](https://prometheus.io/docs/alerting/latest/alertmanager/)
-   [Keep](https://github.com/keephq/keep)
-   [Ansible](https://docs.ansible.com/)
-   [Semaphore](https://semaphoreui.com/)
-   [OpenBao](https://openbao.org/docs/)
-   [Ollama](https://ollama.com/)
-   [pgvector](https://github.com/pgvector/pgvector)

## 12. Project status

OPSORA is an architecture and implementation programme. The diagram and
component list describe the intended design; they are not a claim that
all integrations, dashboards, APIs, or automation workflows are already
implemented.

Track each component as **Planned**, **Installing**, **Configured**,
**Integrated**, or **Production Validated**. Record the tested version,
configuration owner, health check, backup method, and recovery procedure
for every service.

------------------------------------------------------------------------

**OPSORA --- Observe. Investigate. Approve. Automate. Verify.**
