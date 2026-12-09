<div align="center">

<img src="https://raw.githubusercontent.com/BigBrotr/bigbrotr/main/assets/logo.svg" width="96" alt="BigBrotr logo">

# BigBrotr

**Nostr Network Observatory**

[Design and plan](https://bigbrotr.github.io/bigbrotr/)

</div>

BigBrotr is open-source software for observing the Nostr network: it discovers relays, monitors
them, archives public events with their provenance (which relay had which event, first seen when),
and serves the data to anyone who runs it.

## Repositories

| Repository | Status | What it is |
|---|---|---|
| [bigbrotr](https://github.com/BigBrotr/bigbrotr) | **Active · in design** | The observatory, rebuilt in Rust: code, plan and design in one repository. Versions restart at 0.1.0 |
| [nsec-leak-checker](https://github.com/BigBrotr/nsec-leak-checker) | Active | A Nostr DVM that checks whether a private key was published in public events |
| [bigbrotr-python](https://github.com/BigBrotr/bigbrotr-python) | Archived | The Python implementation, versions 1.0 to 6.6.9, with its full history and documentation |
| [nostr-tools](https://github.com/BigBrotr/nostr-tools) | Archived | A Python library for Nostr, used by early BigBrotr versions |
| [relay-shadow-dvm](https://github.com/BigBrotr/relay-shadow-dvm) | Archived | An early DVM experiment for relay recommendations |
| [examples](https://github.com/BigBrotr/examples) | Archived | Examples for the Python library |
| [website](https://github.com/BigBrotr/website) | Archived | The website of the Python version |

All BigBrotr software is MIT-licensed.
