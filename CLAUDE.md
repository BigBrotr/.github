# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This is the **GitHub organization profile repository** for the BigBrotr organization. It contains the special `profile/README.md` file that appears on the organization's main GitHub page at `github.com/bigbrotr`.

## Structure

```
.github/
└── profile/
    └── README.md   # Organization profile page content
```

## Profile README Content

The `profile/README.md` serves as the landing page for the BigBrotr GitHub organization and should:

1. **Clearly communicate the mission**: Explain BigBrotr's research objectives (network observability, relay monitoring, public datasets for Nostr protocol)
2. **Overview the architecture**: High-level description of the microservices system (initializer, finder, monitor, synchronizer, torproxy)
3. **Link to all organization repositories**:
   - `bigbrotr` - Main monitoring infrastructure
   - `nostr-tools` - Python library for Nostr
   - `analysis` - Data analysis notebooks
   - `relay-shadow-dvm` - Privacy-focused relay recommendation DVM
   - `website` - Project website
4. **Provide quick start instructions**: Docker commands for deployment, library installation, notebook setup
5. **Include academic context**: Research impact, citation information, target conferences
6. **Show current metrics**: Live statistics about monitored relays, archived events, database size
7. **Guide contributions**: How to report bugs, submit PRs, use datasets

## Editing Guidelines

When updating `profile/README.md`:

- **Use clear section hierarchy**: The README uses emoji-prefixed headers for visual organization
- **Keep technical accuracy**: All commands, URLs, and technical details must be correct
- **Maintain consistent tone**: Professional academic research project with open-source community focus
- **Update metrics section**: If system metrics change significantly, update the table
- **Link to actual repositories**: Ensure all `github.com/bigbrotr/*` links point to existing repos
- **Include badges**: Status badges for license, protocol, development status enhance credibility

## Key Sections to Maintain

### Mission & Objectives
Clearly states the 5 core objectives: network archival, relay monitoring, topology analysis, dataset creation, open-source tools.

### Architecture Overview
Describes the Docker microservices and PostgreSQL schema without overwhelming detail (full details belong in individual repo READMEs).

### Organization Repositories
Links to all 5 repositories with brief descriptions of their purpose and key features.

### Research Impact
Positions BigBrotr within the academic research landscape, highlighting novelty and target venues.

### Quick Start
Provides copy-paste commands for deploying infrastructure, using the Python library, and running analysis notebooks.

### Academic Use
Citation format and dataset access information for researchers.

## Related Documentation

- Parent project documentation: `/Users/vincenzo/Documents/projects/CLAUDE.md` (research repository overview)
- Main infrastructure: `../bigbrotr/` (Docker services, database schema, Python modules)
- Python library: `../nostr-tools/` (installable package for Nostr development)
- Data analysis: `../analysis/` (Jupyter notebooks for dataset exploration)

## Common Tasks

### Updating Organization Profile

```bash
# Edit the profile README
nano profile/README.md

# Preview changes locally with a Markdown viewer
# Then commit and push to main branch
git add profile/README.md
git commit -m "docs: update organization profile"
git push origin main
```

The changes will appear on the GitHub organization page immediately after pushing.

### Adding New Repository Links

When a new repository is added to the BigBrotr organization:

1. Add entry to the "Organization Repositories" section
2. Include repository name with link
3. Provide 1-2 sentence description
4. List key components or features
5. Specify tech stack
6. Ensure numbering is sequential

### Updating Metrics

The "Current Metrics (Live System)" table should be updated periodically:

- Monitor database size growth
- Track number of monitored relays
- Update Tor relay counts
- Verify system uptime

These metrics demonstrate active development and research progress to visitors.

## Important Notes

- **This is NOT a code repository**: There are no services, applications, or scripts here—only documentation
- **Single file focus**: The primary (and only) content file is `profile/README.md`
- **Organization-wide visibility**: Changes here are public-facing and represent the entire BigBrotr project
- **Markdown formatting**: Uses GitHub Flavored Markdown with emoji, badges, tables, and code blocks
- **No workflows needed**: This repository doesn't require GitHub Actions, CI/CD, or automation
