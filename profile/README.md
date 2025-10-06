# 🔭 BigBrotr

> **Global Observability Infrastructure and Public Dataset for the Nostr Decentralized Network**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Nostr Protocol](https://img.shields.io/badge/Nostr-Protocol-purple)](https://nostr.com)
[![Status](https://img.shields.io/badge/Status-In%20Development-blue)](https://github.com/bigbrotr)
[![GitHub Org](https://img.shields.io/badge/GitHub-bigbrotr-181717?logo=github&logoColor=white)](https://github.com/bigbrotr)
[![Stars](https://img.shields.io/github/stars/bigbrotr?style=social)](https://github.com/bigbrotr)

## What is Nostr?

[Nostr](https://nostr.com) (Notes and Other Stuff Transmitted by Relays) is a decentralized protocol for censorship-resistant social communication. Unlike traditional platforms, Nostr uses cryptographic keypairs for identity and relay servers for message distribution—no blockchain, no central authority, no single point of failure.

---

## 🎯 Mission

BigBrotr is an open-source project dedicated to bringing **transparency, observability, and empirical understanding** to the Nostr decentralized protocol. The project provides the scientific community with comprehensive infrastructure, datasets, and tools to study the dynamics of decentralized social communication networks.

### Core Objectives

1. 📊 **Full Network Archival**: Continuously collect all public events from Nostr relays (clearnet + Tor)
2. 🏥 **Relay Health Monitoring**: Track relay availability, performance, and capabilities (NIP-11, NIP-66)
3. 🕸️ **Network Topology Analysis**: Study relay distribution, event propagation, and social graph dynamics
4. 🔬 **Public Dataset Creation**: Provide anonymized longitudinal datasets for reproducible academic research
5. 🛠️ **Open-Source Tools**: Release MIT-licensed infrastructure for independent research and deployment

---

## 🏗️ Architecture Overview

BigBrotr employs a **microservices architecture** orchestrated via Docker Compose, with PostgreSQL as the central data store:

### Core Services

- **🔧 Initializer**: Bootstrap database with seed relay URLs from community-maintained lists
- **🔍 Finder**: Continuous relay discovery via NIP-65 parsing, public lists scraping, and NIP-11 cross-references
- **🏥 Monitor**: Periodic health checking with RTT measurements (open/read/write) and NIP-11/NIP-66 metadata collection
- **🌐 TorProxy**: SOCKS5 proxy enabling seamless .onion relay access for complete clearnet + darknet coverage
- **📡 Synchronizer**: Parallel event collection from all readable relays with cryptographic validation (secp256k1)
- **⚡ Priority Synchronizer**: Dedicated resources for high-priority relays ensuring zero data loss from critical sources

### Database Schema

**PostgreSQL** stores all data in a normalized relational schema optimized for analytical queries:

- **`events`**: Canonical Nostr event structure (id, pubkey, created_at, kind, tags, content, sig)
- **`relays`**: Complete relay registry (url, network type, insertion timestamp)
- **`events_relays`**: Junction table tracking event propagation (event_id, relay_url, seen_at)
- **`relay_metadata`**: Historical snapshots of relay health and capabilities with temporal granularity

---

## 📦 Organization Repositories

### 1. [bigbrotr](https://github.com/bigbrotr/bigbrotr) ⭐ Main Infrastructure
> Complete monitoring and archival system with Docker microservices, PostgreSQL schema, and Python 3.9+ services

**Key Components**:
- Full event synchronization engine with 3-level concurrency (Process → Thread → Async)
- Relay health monitoring with NIP-11/NIP-66 compliance testing
- Automatic relay discovery and network topology mapping
- Tor integration for .onion relay support
- Configurable batching, pagination, and rate limiting

**Tech Stack**: Docker Compose, PostgreSQL, Python (asyncio, aiohttp, secp256k1, psycopg2)

### 2. [nostr-tools](https://github.com/bigbrotr/nostr-tools) 📚 Python Library
> Production-ready Python library for building Nostr applications with comprehensive protocol support

**Features**:
- Complete NIP-01 implementation (core protocol)
- Event creation, validation, signing, and verification
- Async WebSocket client with auto-reconnection
- Relay capability testing (openable, readable, writable)
- Proof-of-work event generation
- Key management (hex ↔ bech32 conversion)
- Tor support via SOCKS5

**Installation**: `pip install nostr-tools` | [PyPI](https://pypi.org/project/nostr-tools/)

### 3. [analysis](https://github.com/bigbrotr/analysis) 📊 Data Analysis Suite
> Jupyter notebooks and Python scripts for analyzing BigBrotr datasets

**Notebooks**:
- Database statistics and event distribution analysis
- Relay health and uptime longitudinal studies
- Event propagation and redundancy measurements
- Social graph reconstruction from follow lists (kind:3)
- User behavior and multi-relay usage patterns

**Tech Stack**: Jupyter, pandas, polars, matplotlib, seaborn, scipy

### 4. [relay-shadow-dvm](https://github.com/bigbrotr/relay-shadow-dvm) 🔮 Privacy DVM
> Data Vending Machine providing privacy-focused relay recommendations using BigBrotr data

**Capabilities**:
- Personalized relay recommendations based on threat models
- Social graph analysis for following-based suggestions
- Geographic diversity optimization for anonymity
- Censorship resistance scoring
- Real-time network health integration

**Tech Stack**: Node.js, PostgreSQL, Nostr DVM protocol

### 5. [website](https://github.com/bigbrotr/website) 🌐 Project Website
> Official BigBrotr website with documentation, guides, and API references

**Coming Soon**: Public relay explorer, interactive dashboards, dataset download portal

---

## 🔬 Research Impact

### Scientific Contributions

BigBrotr addresses critical gaps in decentralized protocol research:

1. **First Complete Public Dataset**: Longitudinal Nostr event archive with temporal relay provenance
2. **First Open-Source Observatory**: Systematic monitoring of clearnet + Tor relay infrastructure
3. **First Empirical Validation**: Testing theoretical censorship resistance properties with real data
4. **Reproducible Methodologies**: Open-source tools enabling independent research replication

### Target Conferences

- **ACM IMC** (Internet Measurement Conference)
- **ACM CoNEXT** (Conference on Emerging Networking Experiments and Technologies)
- **IEEE EuroS&P** (European Symposium on Security and Privacy)
- **USENIX Security**

---

## 🚀 Quick Start

### Prerequisites

- Docker & Docker Compose
- PostgreSQL client (optional, for direct DB access)
- Git

### Deploy BigBrotr Infrastructure

```bash
# Clone main repository
git clone https://github.com/bigbrotr/bigbrotr.git
cd bigbrotr

# Configure environment
cp .env.example .env
nano .env  # Edit with your settings

# Start all services
docker-compose up -d

# View logs
docker-compose logs -f synchronizer
docker-compose logs -f monitor

# Check relay discovery
docker-compose logs -f finder
```

### Install Python Library

```bash
pip install nostr-tools
```

```python
import asyncio
from nostr_tools import Client, Relay, generate_keypair

async def main():
    private_key, public_key = generate_keypair()
    relay = Relay("wss://relay.damus.io")
    client = Client(relay, timeout=10)

    async with client:
        print(f"✅ Connected to {relay.url}")

asyncio.run(main())
```

### Run Analysis Notebooks

```bash
# Clone analysis repository
git clone https://github.com/bigbrotr/analysis.git
cd analysis

# Install dependencies
pip install -r requirements.txt

# Start Jupyter
jupyter notebook analysis/src/
```

---

## 📈 Current Metrics (Live System)

| Metric | Value | Updated |
|--------|-------|---------|
| **Monitored Relays** | 1000+ | Daily |
| **Archived Events** | Growing | Real-time |
| **Database Size** | 600+ GB | Continuous |
| **Uptime** | 99%+ | 24/7 monitoring |
| **Tor Relays Tracked** | 100+ | Daily discovery |

---

## 🤝 Contributing

Contributions from the community are welcome! BigBrotr is MIT-licensed and designed for collaborative development.

### Ways to Contribute

1. **🐛 Report Bugs**: Open issues for bugs or unexpected behavior
2. **💡 Suggest Features**: Propose new analyses, visualizations, or infrastructure improvements
3. **🔧 Submit PRs**: Code contributions for fixes, features, or documentation
4. **📊 Share Research**: Use our datasets and share your findings
5. **🌐 Deploy Instances**: Run independent BigBrotr nodes and contribute observations

### Development Setup

```bash
# Fork repository on GitHub
git clone https://github.com/YOUR_USERNAME/bigbrotr.git
cd bigbrotr

# Create feature branch
git checkout -b feature/amazing-contribution

# Make changes, test locally with Docker
docker-compose up -d

# Commit and push
git add .
git commit -m "feat: add amazing contribution"
git push origin feature/amazing-contribution

# Open Pull Request on GitHub
```

---

## 📚 Documentation

Full documentation is available in each repository:

- **[bigbrotr](https://github.com/bigbrotr/bigbrotr)**: Infrastructure setup, Docker configuration, database schema
- **[nostr-tools](https://github.com/bigbrotr/nostr-tools)**: Python library API reference and usage examples
- **[analysis](https://github.com/bigbrotr/analysis)**: Analysis notebooks and data exploration guides
- **[relay-shadow-dvm](https://github.com/bigbrotr/relay-shadow-dvm)**: DVM deployment and configuration
- **[website](https://github.com/bigbrotr/website)**: Project website source and content

---

## 🎓 Academic Use

### Citing BigBrotr

If you use BigBrotr data or infrastructure in your research, please cite:

```bibtex
@misc{imperati2025bigbrotr,
  author = {Imperati, Vincenzo},
  title = {BigBrotr: Global Observability Infrastructure for the Nostr Decentralized Network},
  year = {2025},
  url = {https://github.com/bigbrotr}
}
```

### Dataset Access

**Public Datasets** (coming soon):
- Anonymized event archives (monthly snapshots)
- Relay health metrics (hourly aggregations)
- Network topology data (daily snapshots)
- Social graph structures (quarterly exports)

All datasets will be released under **Open Data Commons Open Database License (ODbL)**.

---

## 🔗 Community & Contact

### Connect With Us

- 🐙 **GitHub**: [@bigbrotr](https://github.com/bigbrotr)
- 📧 **Email**: [hello@bigbrotr](mailto:hello@bigbrotr)

---

## 🌟 Support the Project

If you find BigBrotr useful for your research or projects, please consider:

- ⭐ Starring our repositories
- 📢 Citing us in your publications
- 🤝 Contributing code, datasets, or documentation
- 🔗 Sharing with the Nostr and research communities

---

<div align="center">

**Built for the Nostr ecosystem and open science**

[Main Repo](https://github.com/bigbrotr/bigbrotr) • [Python Library](https://github.com/bigbrotr/nostr-tools) • [Analysis Tools](https://github.com/bigbrotr/analysis)

</div>
