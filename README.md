<h1 align="center">Kranthi Kumar Purimitla.</h1>

<h3 align="center">Observability Engineer &nbsp;|&nbsp; Dynatrace Platform & Extension Engineering</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/kranthipurimitla/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://github.com/KranthiPurimitla"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"></a>
  <a href="mailto:kranthikumarpurimitla@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Dynatrace-Extensions_2.0-1496FF?style=flat-square&logo=dynatrace&logoColor=white" alt="Dynatrace">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/REST_APIs-OAuth_2.0_·_JWT-315B78?style=flat-square" alt="REST APIs">
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git">
  <img src="https://img.shields.io/badge/Bengaluru,_India-555555?style=flat-square" alt="Location">
</p>

<p align="center">
Observability Engineer with 5+ years in IT, specializing in Dynatrace platform engineering, custom Extensions 2.0, Python-based integrations, monitoring automation and enterprise observability. Most of my work sits at the point where a vendor API, a storage array or a network device needs to become properly modeled entities, metrics and problems inside Dynatrace — so I spend as much time on topology design and authentication as on the platform itself.
</p>

---

## 🔧 What I Work On

| Area | What that looks like day to day |
|---|---|
| **Extension engineering** | Dynatrace Extensions 2.0 in Python, YAML and the Extension SDK for infrastructure, applications, third-party APIs and databases · topology and entity modeling · REST API integrations with OAuth 2.0, JWT and API keys, credentials pulled from CyberArk rather than stored in the extension |
| **Platform administration** | Dynatrace SaaS environments — OneAgent, ActiveGate, Management Zones, tagging, dashboards, Synthetic HTTP monitors · alert engineering with Alerting Profiles, tags and event filters so teams see problems, not noise · DQL for operational analysis |
| **Event processing & troubleshooting** | SNMP polling and trap handling through ActiveGate and OpenPipeline into Davis problem generation · troubleshooting extension packaging, schema validation, deployment, authentication and metric ingestion |

---

## 🧰 Technical Skills

| Category | Skills |
|---|---|
| **Observability** | Dynatrace SaaS · OneAgent · ActiveGate · Extensions 2.0 · Extension SDK · DQL · Davis · OpenPipeline · Management Zones · Alerting Profiles · Synthetic Monitoring |
| **Development & APIs** | Python · aiohttp · SQL · YAML · JSON · REST APIs · OAuth 2.0 · JWT · API Keys |
| **Infrastructure & Monitoring** | Linux / RHEL · VMware · VMware SD-WAN / VeloCloud · Pure Storage · NetApp · SNMP · Genesys Cloud · Network Monitoring · Database Monitoring |
| **DevOps & Tools** | Git · GitHub · Azure DevOps · VS Code · Postman |
| **ITSM & Security** | BMC Helix ITSM · JIRA · CyberArk · Credential Vault |

---

## ⚙️ Dynatrace Engineering

> Administering Dynatrace and building for Dynatrace are different jobs, and I do both.

A typical piece of engineering work starts with a stakeholder requirement — *"we need to see storage capacity trends"*, *"we need alerts when an SD-WAN link degrades"* — and ends with a packaged Extension 2.0 running on an ActiveGate. In between:

- **Extension architecture** — what the extension polls, how often, how it authenticates, and how the `extension.yaml` is structured
- **Topology design** — custom entity types, relationships and dimensions so metrics attach to the right entity and problems surface in the right context
- **Metric design** — translating operational and business questions into measurable metrics with stable dimensions
- **API integration** — authenticated Python clients against vendor REST APIs, with asynchronous polling via aiohttp where it keeps collection efficient
- **Event processing** — OpenPipeline rules for enrichment and categorization, and Davis problem generation for SNMP trap events
- **Production troubleshooting** — schema validation failures, deployment issues, ActiveGate configuration, credential problems and metric ingestion gaps

To be clear about scope: I design and build the extensions and integrations. I am not an enterprise architect and don't manage a team — the depth here is in the engineering, not the title.

---

## 🛠️ Selected Engineering Work

> The extensions below were built for client environments and are not published here. Happy to walk through the design and implementation in conversation.

### 💾 Pure Storage Monitoring
`Python` `Pure1 REST API` `Dynatrace Extensions 2.0` `OAuth 2.0 / JWT`

Dynatrace extension for Pure Storage FlashArray monitoring through the Pure1 REST API. Covers authentication and credential handling, and ingests array capacity, volume metrics, latency, port health and bandwidth as Dynatrace metrics.

### 🌐 VMware SD-WAN / VeloCloud Monitoring
`Python` `VMware SD-WAN Orchestrator API v2` `Dynatrace`

Integration against the VeloCloud Orchestrator API v2 for edge and link monitoring. Collects latency, jitter, packet loss and service health, modeled with dimensions and topology that allow analysis per edge and per link in Dynatrace.

### 📡 SNMP & SNMP Trap Monitoring
`SNMP` `OIDs / MIBs` `ActiveGate` `OpenPipeline` `Davis`

Infrastructure monitoring via SNMP polling of OIDs defined from vendor MIBs, plus trap ingestion through ActiveGate. Trap varbinds are processed in OpenPipeline for enrichment and categorization, then mapped to Davis problem generation.

### ☎️ Genesys Cloud Monitoring
`Python` `aiohttp` `Genesys Cloud Conversations & Analytics APIs` `Dynatrace`

Contact-center monitoring integration using the Genesys Cloud Conversations and Analytics APIs. Asynchronous API processing with aiohttp, with results aggregated into operational metrics for Dynatrace.

### 🗄️ SQL Monitoring
`Python` `SQL` `Dynatrace Extension SDK`

Custom SQL monitoring extension that converts database query results and business requirements into Dynatrace metrics. This work received customer and Dynatrace specialist appreciation for the monitoring logic and implementation approach.

---

## 💼 Professional Background

| | Role | Focus |
|---|---|---|
| **UST** <br> 2024 – Present | Observability Engineer / Dynatrace Extension Developer | Dynatrace platform engineering, Extensions 2.0, Python integrations, monitoring architecture, API integrations, enterprise observability |
| **Tech Mahindra** <br> 2021 – 2024 | Dynatrace Administrator | Dynatrace administration, OneAgent, application and infrastructure monitoring, dashboards, alerting and production troubleshooting in an enterprise banking environment |

---

## 🏆 Recognition

- ⭐ **Dynatrace Extension Manager Recognition** — from Dynatrace HQ, Austria, for custom extension work
- 🎖️ **USStar Award — Excellence in Extension Development** — awarded twice
- 🥇 **BRAVO Award — Distinguished**

---

## 📜 Certifications

| Certification | Issuer | Verify |
|---|---|---|
| Dynatrace Associate | Dynatrace | [Credential](https://www.credly.com/badges/7ac36188-a0de-4471-946e-411cad8d10bf/linked_in_profile) |
| Claude Certified Developer – Foundations | Anthropic | [Credential](https://www.credly.com/badges/ecff9851-3ffd-4a28-8cb0-b932bf048144/linked_in_profile) |
| Claude Certified Associate - Foundations | Anthropic | [Credential](https://www.credly.com/badges/80cc0e63-d71a-4f29-ba4b-d1a30afe984d/linked_in_profile) |
| Claude Certified Architect - Foundations | Anthropic | [Credential](https://www.credly.com/badges/37ba52af-79bc-4495-9009-5ddad828d4f4/linked_in_profile) |
| Claude Certified Architect - Professional | Anthropic | [Credential](https://www.credly.com/badges/ba5df205-c447-4766-80e7-c96191c3bc37/linked_in_profile) |

---

## 🎯 Current Focus

- Preparing for the **Dynatrace Professional** certification
- Deeper work on **OpenPipeline** processing and **DQL** for operational analysis
- Refining extension design patterns — topology, dimensions and authentication — across new vendor integrations

---

<p align="center">
  <a href="https://www.linkedin.com/in/kranthipurimitla/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="https://github.com/KranthiPurimitla">GitHub</a> &nbsp;·&nbsp;
  <a href="mailto:kranthikumarpurimitla@gmail.com">kranthikumarpurimitla@gmail.com</a>
  <br>
  <sub>Bengaluru, India</sub>
</p>
