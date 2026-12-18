<div align="center">

# Nexora

**A control plane for monitoring and managing Linux infrastructure.**

[![Python](https://img.shields.io/badge/Python-3.12%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Backend](https://img.shields.io/badge/Backend-Django-092E20?logo=django&logoColor=white)](https://www.djangoproject.com/)
[![Desktop](https://img.shields.io/badge/Desktop-PySide6-41CD52?logo=qt&logoColor=white)](https://doc.qt.io/qtforpython-6/)
[![Database](https://img.shields.io/badge/Database-PostgreSQL-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![License](https://img.shields.io/badge/License-MIT-64748B)](LICENSE)

[Backend](https://github.com/kapusta123b/NexoraBackend) · [Agent](https://github.com/kapusta123b/NexoraAgent) · [Desktop](https://github.com/kapusta123b/NexoraDesktop) · [Desktop releases](https://github.com/kapusta123b/NexoraDesktop/releases)

</div>

> [!WARNING]
> **Nexora is experimental software and is not ready for production or Internet-facing deployment.**

Nexora is a distributed Linux infrastructure monitoring and remote-management project. It brings host telemetry, hardware inventory and structured administrative operations into one desktop console.

This repository is the **home of the Nexora project**. It contains the high-level documentation, architecture overview and demonstrations. The application itself is split into three independent repositories, each with its own code, README and release cycle.

## Contents

- [What Nexora does](#what-nexora-does)
- [Architecture](#architecture)
- [Repositories](#repositories)
- [Screenshots and demonstrations](#screenshots-and-demonstrations)
- [Installation](#installation)
  - [1. Deploy the backend](#1-deploy-the-backend)
  - [2. Register a Linux agent](#2-register-a-linux-agent)
  - [3. Start the desktop application](#3-start-the-desktop-application)
  - [4. Verify the first connection](#4-verify-the-first-connection)
- [Command catalog](#command-catalog)
- [Communication and data flow](#communication-and-data-flow)
- [Security and limitations](#security-and-limitations)
- [Development and releases](#development-and-releases)
- [License](#license)

## What Nexora does

Nexora consists of three components:

| Component | Responsibility | Main technologies |
| --- | --- | --- |
| **Backend** | Agent registration, REST API, telemetry and hardware persistence, command queue and results | Python, Django, Django REST Framework, PostgreSQL |
| **Agent** | Linux host metrics, hardware discovery, command polling, validation and execution | Python, `asyncio`, HTTPX, psutil, Linux utilities |
| **Desktop** | Operator interface for fleet overview, host details, performance, commands and results | PySide6, Qt workers/signals, HTTPX, pyqtgraph |

### Monitoring and historical telemetry

- Register monitored machines and display online/offline state, last-seen timestamps and uptime.
- Collect CPU, memory, swap, storage, network and thermal measurements where the host exposes the relevant counters or sensors.
- Store metric snapshots and retrieve historical data by agent, time window and resource-specific filters.
- Present fleet status, per-agent summaries and time-series performance graphs in the desktop application.
- Keep desktop network operations off the Qt UI thread using workers, signals, pollers and state stores.

### Hardware inventory

The agent performs best-effort discovery of:

- CPU model, architecture, core/thread counts, frequency and cache details;
- GPU devices, including NVIDIA VRAM and driver details when `nvidia-smi` is available;
- system memory;
- motherboard and BIOS information exposed by Linux;
- block-storage devices and network interfaces.

The backend stores the inventory as structured categories, and the desktop displays it on a dedicated hardware page. The collected fields depend on the host kernel, hardware, installed utilities and permissions. Missing fields are possible and do not necessarily indicate a hardware problem.

### Remote operations

Nexora includes a registry of **81 predefined command definitions** across 11 populated categories. The agent validates command payloads locally, executes registered handlers and reports results to the backend. The desktop provides Detail and Fleet command workflows, a dynamic command builder and command-result inspection.

The command system is designed around predefined handlers rather than arbitrary shell text. This reduces some input risks, but it does not make remote execution safe without strong authentication, authorization, least privilege and operational controls. See [Security and limitations](#security-and-limitations).

## Architecture

```mermaid
flowchart LR
    subgraph Hosts[Monitored Linux hosts]
        Agent[Nexora Agent]
        Tools[Linux utilities and Docker CLI]
        Agent --> Tools
    end

    subgraph ControlPlane[Nexora backend]
        API[Django REST API]
        DB[(PostgreSQL)]
        API <--> DB
    end

    subgraph Operator[Operator workstation]
        Desktop[PySide6 Desktop]
    end

    Agent -->|Registration and hardware inventory| API
    Agent -->|Heartbeat and metrics| API
    Agent -->|Poll pending commands| API
    Agent -->|Submit command results| API
    Desktop <-->|REST API| API
```

The agent initiates outbound HTTP requests to the backend. The backend does not open inbound connections to monitored machines. This polling model can work behind NAT and ordinary host firewalls without exposing an agent-side listening port.

## Repositories

The repositories are independent Git projects. Clone only the components you need.

| Repository | Contains | Documentation |
| --- | --- | --- |
| **Nexora** | Project overview, architecture, screenshots and cross-component documentation | You are here |
| **NexoraBackend** | Django project, API, database models, migrations, Dockerfile, Compose and Nginx configuration | [Backend README](https://github.com/kapusta123b/NexoraBackend#readme) |
| **NexoraAgent** | Linux agent, telemetry and inventory collectors, command catalog, validators, executors and installer | [Agent README](https://github.com/kapusta123b/NexoraAgent#readme) |
| **NexoraDesktop** | PySide6 application, API clients, workers, pollers, stores, charts and command workflows | [Desktop README](https://github.com/kapusta123b/NexoraDesktop#readme) |

Component versions can be released independently. A matching version number does not automatically guarantee compatibility. Check the release notes of all components before upgrading a working deployment.

## Screenshots and demonstrations

<div align="center">

<img width="333" alt="Nexora CPU and memory monitoring" src="https://github.com/user-attachments/assets/c0c6292f-8ce9-4182-b533-fcc122c1c8ad" />
<img width="333" alt="Nexora agents list" src="https://github.com/user-attachments/assets/d7a601cb-0974-412b-b41d-0301414e2f89" />
<img width="333" alt="Nexora command builder" src="https://github.com/user-attachments/assets/4033c191-6b03-49b8-a134-35519e3319ad" />

</div>

### Command Builder

Select a target agent, choose a predefined operation, fill in its typed parameters and review the JSON payload before submitting it.

![Command Builder demonstration](docs/assets/command-builder.gif)

### Logs Inspector

Request selected log sources from an agent, then inspect the stored command history, output and structured errors. This is command-driven inspection, not continuous log streaming.

![Logs Inspector demonstration](docs/assets/logs-inspector.gif)

## Installation

The recommended order is:

1. Deploy **NexoraBackend** and make its API reachable.
2. Register one or more **NexoraAgent** instances against that API.
3. Start **NexoraDesktop** and point it at the backend.

The steps below describe the current source implementation. They are intended for a local lab or a restricted development network, not a production deployment.

### Prerequisites

| Component | Requirements |
| --- | --- |
| Backend host | Docker Engine and the Docker Compose plugin; TCP port `80` available for the supplied Nginx service |
| Agent host | Linux, Python 3.12 or newer, `python3-venv`, and network access to the backend API |
| Desktop workstation | Python 3.12 or newer, a supported graphical desktop environment, and network access to the backend API |

Optional host tools enable additional agent features:

- Docker CLI and permission to access the Docker daemon for Docker commands;
- `systemd` and `journalctl` for service and journal operations;
- `lscpu`, `lspci`, `lsblk`, `iproute2` and related Linux utilities for hardware and system inspection;
- `nvidia-smi` for additional NVIDIA GPU information.

The agent's full feature set targets Linux. Some inventory fields and commands will be unavailable when the relevant utility, sensor, service manager or permission is missing.

### 1. Deploy the backend

The backend is the central service. It stores agent records, hardware inventory, metric history and command state. Deploy it before registering agents.

#### 1.1. Clone the repository

```bash
git clone https://github.com/kapusta123b/NexoraBackend.git
cd NexoraBackend
```

The Django project lives in `backend/`. Docker and deployment files are in the repository root.

#### 1.2. Create the environment file

Create a `.env` file in the **NexoraBackend repository root**, next to `docker-compose.yml`.

Generate values for the Django secret and PostgreSQL password:

```bash
SECRET_KEY="$(python3 -c 'import secrets; print(secrets.token_urlsafe(64))')"
DB_PASS="$(python3 -c 'import secrets; print(secrets.token_urlsafe(32))')"

cat > .env <<ENV_VARS
SECRET_KEY=${SECRET_KEY}
DEBUG=False
ALLOWED_HOSTS=localhost,127.0.0.1
DB_NAME=nexora
DB_USER=nexora
DB_PASS=${DB_PASS}
DB_HOST=db
DB_PORT=5432
ENV_VARS

chmod 600 .env
```

For a backend accessed from another machine, replace `localhost,127.0.0.1` in `ALLOWED_HOSTS` with the actual hostname or IP address used by clients. Do not put URL schemes or paths in `ALLOWED_HOSTS`.

The `.env` file contains secrets. It is ignored by Git and must never be committed or shared.

#### 1.3. Validate and start the services

```bash
docker compose config --quiet
docker compose up -d --build
docker compose ps
```

Follow the API logs:

```bash
docker compose logs -f api
```

The API container entrypoint runs Django migrations and `collectstatic` before starting Gunicorn. PostgreSQL data is stored in a named Docker volume.

The supplied Compose stack publishes Nginx on host port `80`. The API container's port `8000` is internal to the Docker network; it is not published directly to the host.

#### 1.4. Check the API

On the backend host:

```bash
curl -i http://127.0.0.1/api/v1/agents/
```

The API base URL for clients on the same host is:

```text
http://127.0.0.1/api/v1/
```

For clients on another machine, use the backend host's reachable address, for example:

```text
http://192.0.2.10/api/v1/
```

Replace the example address with the actual address of your backend. This is plain HTTP in the supplied deployment and should only be used on a trusted, restricted network.

Optional: create a Django admin account:

```bash
docker compose exec api python manage.py createsuperuser
```

The admin interface is available at `/admin/` on the backend host. The REST API is mounted under `/api/v1/`.

For troubleshooting:

```bash
docker compose logs -f db
docker compose logs -f nginx
docker compose logs -f api
```

To stop the services without deleting the database volume:

```bash
docker compose down
```

Do **not** add `-v` unless you intentionally want to remove the named volumes and their stored database data.

For backend-specific configuration, API routes and deployment details, see the [NexoraBackend README](https://github.com/kapusta123b/NexoraBackend#readme).

### 2. Register a Linux agent

The agent runs on each monitored Linux host. It sends telemetry and polls the backend for commands; it does not listen for inbound connections.

> [!IMPORTANT]
> The `install.sh` currently present in NexoraAgent is a **legacy monorepo installer**. It still clones the old `NexoraControl` repository and expects an `agent/` subdirectory. Do not use that script with the new standalone repository. Until the installer is migrated, use the source-based setup below.

#### 2.1. Install prerequisites

On Debian or Ubuntu, install the basic Python prerequisites with:

```bash
sudo apt update
sudo apt install -y python3 python3-venv python3-pip git
```

Install optional system tools separately if you need the corresponding monitoring or command features.

#### 2.2. Clone and install the agent

```bash
git clone https://github.com/kapusta123b/NexoraAgent.git
cd NexoraAgent

python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Run the following commands from the **NexoraAgent repository root** so the application can find its local `.env` file.

#### 2.3. Seed the initial configuration

The current setup flow reads the settings object before displaying its interactive prompts. For that reason, create the initial `.env` file before running setup:

```bash
cat > .env <<'AGENT_ENV'
NEXORA_API_URL=http://BACKEND_HOST/api/v1/
NEXORA_AGENT_ID=0
NEXORA_TOKEN=bootstrap-placeholder
NEXORA_HEARTBEAT_INTERVAL=5
NEXORA_COMMAND_INTERVAL=2
AGENT_ENV

chmod 600 .env
```

Replace `BACKEND_HOST` with the hostname or IP address of the backend. For example, if the backend is at `192.0.2.10`, use:

```text
NEXORA_API_URL=http://192.0.2.10/api/v1/
```

Do not use `127.0.0.1` on a remote agent host: that address refers to the agent machine itself, not the backend server.

The agent ID and token above are bootstrap placeholders. The interactive registration flow replaces them with the values returned by the backend.

#### 2.4. Register the machine

```bash
python main.py setup
```

The setup flow asks for the API URL and a display name for the machine. It then registers the agent, saves the assigned ID and bearer token to `.env`, and submits the available hardware inventory. The configuration writer sets the file permissions to `0600`.

#### 2.5. Start the agent

```bash
python main.py run
```

Keep the process running while testing. Press `Ctrl+C` to stop it.

Default intervals:

| Loop | Default | Environment variable |
| --- | ---: | --- |
| Heartbeat and metrics | 5 seconds | `NEXORA_HEARTBEAT_INTERVAL` |
| Pending command polling | 2 seconds | `NEXORA_COMMAND_INTERVAL` |

The agent's `.env` contains a machine-specific credential. Do not commit it, copy it to another host or include it in logs or screenshots.

For the current command list, host requirements, configuration and limitations, see the [NexoraAgent README](https://github.com/kapusta123b/NexoraAgent#readme).

### 3. Start the desktop application

The desktop is the operator interface. It communicates with NexoraBackend over HTTP and does not connect directly to monitored machines.

#### 3.1. Clone the repository

```bash
git clone https://github.com/kapusta123b/NexoraDesktop.git
cd NexoraDesktop
```

#### 3.2. Install dependencies

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

#### 3.3. Configure the backend URL

Start the application from the repository root:

```bash
python main.py
```

Open **Settings** and set the API base URL. For a backend running on the same machine with the supplied Compose configuration, use:

```text
http://127.0.0.1/api/v1/
```

For a remote backend, use its reachable address, for example:

```text
http://192.0.2.10/api/v1/
```

The current Desktop settings default is `http://127.0.0.1:8000/api/v1/`, but the supplied Compose file does not publish port `8000` to the host. Change the URL to the Nginx endpoint on port `80`, unless you have deliberately configured a different deployment.

The Settings connection test checks API reachability; it does not authenticate an operator. The current desktop client still initializes its API client with a placeholder bearer token. A proper operator login and secure credential lifecycle are not implemented.

#### 3.4. AppImage releases

The intended Linux distribution format is an AppImage attached to a versioned [NexoraDesktop GitHub Release](https://github.com/kapusta123b/NexoraDesktop/releases). When an actual AppImage asset is published, download it, make it executable and launch it:

```bash
chmod +x NexoraDesktop-*.AppImage
./NexoraDesktop-*.AppImage
```

A source tag does not automatically mean that an AppImage is available. Check the release assets before expecting a downloadable binary. AppImage files belong in GitHub Release assets, not in the source Git history.

For desktop features, source setup and packaging status, see the [NexoraDesktop README](https://github.com/kapusta123b/NexoraDesktop#readme).

### 4. Verify the first connection

After the backend is running, the agent has completed registration and the desktop is configured:

1. Check that the backend API responds at `/api/v1/agents/`.
2. Check that the agent process is still running and can reach the backend.
3. Open NexoraDesktop and refresh the agent list.
4. Open the registered machine and inspect its overview and hardware inventory.
5. Wait for metric samples to arrive, then inspect the performance pages.
6. Test commands only on a machine you own or are explicitly authorized to administer. Start with read-only inspection commands.

If the agent does not appear, inspect the agent terminal output and the backend logs:

```bash
docker compose logs -f api
```

The backend and agent repositories contain component-specific troubleshooting information.

## Command catalog

The current registry contains **81 predefined command definitions**:

| Category | Commands | Examples |
| --- | ---: | --- |
| Docker | 18 | Containers, logs, stats, inspect and lifecycle operations |
| Docker Images | 4 | List, inspect, history and pull |
| Docker Networks | 2 | List and inspect |
| Docker Volumes | 2 | List and inspect |
| Docker Compose | 3 | Services, containers and logs |
| System | 12 | OS, uptime, CPU, memory, disk and kernel information |
| Processes | 4 | Process list, details, threads and process tree |
| Services | 9 | `systemd` status, logs, start, stop and restart |
| Network | 11 | Interfaces, routes, sockets, DNS and connectivity checks |
| Storage | 7 | Filesystems, block devices, mounts, swap and disk usage |
| Diagnostics | 9 | Journal errors, boot status, failed units and time synchronization |
| **Total** | **81** | 11 populated categories; `Custom` is reserved for future work |

Each definition can describe typed fields, required values, defaults, ranges, patterns, risk metadata and a timeout. Shared and command-specific validators check payloads on the agent.

The desktop offers two command workflows:

- **Detail Commands** — configure and submit a command for the currently selected agent, then inspect its execution history.
- **Fleet Commands** — browse the command catalog, filter by category and select a target agent. Despite the name, this is **not** broadcast execution across all hosts.

The Logs view retrieves selected Docker, Compose, `systemd` and journal-related output through commands. It is not a continuous log aggregation or streaming service.

The desktop currently maintains a parallel command-metadata map for generating forms. Until the command catalog is served centrally by the API, changes to command IDs, fields and risk metadata must be coordinated between NexoraAgent and NexoraDesktop. The agent-side handler registry and validators remain authoritative for what can actually execute.

## Communication and data flow

### Agent registration and monitoring

1. The agent registers with the backend and receives an agent ID and bearer token.
2. It collects available hardware metadata and submits it to the system-information endpoint.
3. Its heartbeat loop periodically sends current metrics and uptime.
4. The backend updates the agent's state and stores metric snapshots.
5. The desktop retrieves agent metadata, inventory and metric history through the REST API.

### Command lifecycle

```text
Desktop creates command
          |
          v
Backend stores PENDING command
          |
          v
Agent polls and receives command
          |
          v
Agent validates payload and resolves handler
          |
          v
Agent executes the registered operation
          |
          v
Agent submits result and status
          |
          v
Backend stores result; Desktop displays history
```

The persisted lifecycle is:

```text
PENDING -> RUNNING -> SUCCESS
                   -> FAILED
```

### Live events

Django Channels and a WebSocket consumer exist in the source, but the supplied Compose deployment starts Gunicorn against the WSGI application and uses an in-memory channel layer. A production ASGI/WebSocket deployment is not included in the current setup. Treat live WebSocket functionality as experimental and do not rely on it for the default deployment.

## Security and limitations

Nexora is still a development project. The following limitations are important:

- **No production-grade operator authentication:** the desktop currently sends a placeholder bearer token. OAuth2/OIDC with PKCE is a planned direction, not an implemented feature.
- **Incomplete backend authorization:** the backend's default DRF permission policy is permissive and resource-level ownership checks are not complete. Do not assume that endpoints are protected merely because a client sends a token.
- **Agent credentials are bearer tokens:** agents currently store a per-agent UUID token in a local `.env`. Per-agent client certificates, mutual TLS, secure enrollment, renewal and revocation are not implemented.
- **Plain HTTP in the supplied deployment:** Nginx listens on port `80`; TLS termination and production proxy hardening are not included.
- **Remote command execution is sensitive:** payload validation and `shell=False` reduce some risks but do not replace authentication, authorization, least privilege or an audit policy.
- **Privileged host access:** Docker socket access or membership in the `docker` group can grant privileges effectively equivalent to root. Some system commands also require additional permissions.
- **WebSockets are experimental:** the default Compose deployment does not provide a production ASGI/WebSocket path.
- **The standalone agent installer is not ready:** `NexoraAgent/install.sh` still refers to the former monorepo layout. Use the documented source-based installation until the installer is migrated and tested.

Use Nexora only in a controlled development environment or restricted lab network, with machines you own or are explicitly authorized to administer. Do not expose the current deployment directly to the Internet.

## Development and releases

The four repositories have different responsibilities:

- [Nexora](https://github.com/kapusta123b/Nexora) — project-level documentation and demonstrations;
- [NexoraBackend](https://github.com/kapusta123b/NexoraBackend) — API, persistence and server deployment;
- [NexoraAgent](https://github.com/kapusta123b/NexoraAgent) — Linux host-side collection and command execution;
- [NexoraDesktop](https://github.com/kapusta123b/NexoraDesktop) — operator GUI and desktop packaging.

Each component has its own Git history, tags and GitHub Releases. Release components independently and document which Backend, Agent and Desktop versions are expected to work together. Do not assume that updating one repository is always compatible with the others.

### Current engineering priorities

- Replace placeholder desktop credentials with real operator authentication.
- Implement endpoint-level permissions and resource ownership checks.
- Migrate agent identity to one-time enrollment and individual mTLS certificates.
- Add HTTPS and a supported ASGI/WebSocket deployment where needed.
- Migrate and test the standalone Linux agent installer and update mechanism.
- Make AppImage packaging reproducible and publish checksummed Release assets.
- Add integration tests for registration, telemetry, command execution, credential revocation and failure recovery.

## License

Nexora is distributed under the [MIT License](LICENSE).
