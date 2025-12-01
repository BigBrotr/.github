# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This is the `.github` repository for the BigBrotr organization. It contains only the organization profile README displayed at github.com/bigbrotr. There is no application code, build system, or tests.

## Structure

- `profile/README.md` - The organization profile displayed on GitHub (markdown with HTML for centering/badges)
- `LICENSE` - MIT license

## Editing Guidelines

When modifying the profile README:
- Preserve the centered `<div align="center">` sections for headers and footers
- Keep badge URLs in the standard shields.io format
- Maintain the project listing structure for consistency across BigBrotr repositories
- External links should point to bigbrotr.com (product site), GitHub repos, or PyPI

## Related Repositories

The profile documents these BigBrotr projects (stored in separate repos):
- **bigbrotr** - Network monitoring infrastructure (Python, PostgreSQL, Docker)
- **nostr-tools** - Python library for Nostr protocol
- **relay-shadow-dvm** - Relay recommendation DVM (Node.js)
- **analysis** - Jupyter notebooks for network analysis
- **website** - Documentation site (Astro/Starlight)
