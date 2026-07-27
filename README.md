# stevefulme1.datadog

Ansible collection for managing Datadog resources through the Datadog API.

## Status

Pre-release (v0.1.0). Under active development.

## Requirements

- Ansible >= 2.15
- Python >= 3.10
- A Datadog account with API and Application keys

## Installation

Install from Ansible Galaxy:

```bash
ansible-galaxy collection install stevefulme1.datadog
```

Or install from source:

```bash
git clone https://github.com/stevefulme1/ansible-datadog.git
cd ansible-datadog
ansible-galaxy collection build
ansible-galaxy collection install stevefulme1-datadog-*.tar.gz
```

## Authentication

All modules require Datadog API credentials. Set them as environment variables
or pass them directly to each module:

**Environment variables (recommended):**

```bash
export DD_API_KEY="your-api-key"
export DD_APP_KEY="your-application-key"
# Optional: specify a non-default Datadog site
export DD_SITE="datadoghq.com"
```

**Module parameters:**

```yaml
- name: Create a monitor
  stevefulme1.datadog.monitor:
    api_key: "{{ datadog_api_key }}"
    app_key: "{{ datadog_app_key }}"
    site: "datadoghq.com"
    state: present
    name: "CPU usage alert"
    type: "metric alert"
    query: "avg(last_5m):avg:system.cpu.user{*} > 90"
```

## Usage Example

```yaml
---
- name: Configure Datadog monitoring
  hosts: localhost
  connection: local
  gather_facts: false

  tasks:
    - name: Create a Datadog monitor
      stevefulme1.datadog.monitor:
        state: present
        name: "High CPU on web servers"
        type: "metric alert"
        query: "avg(last_5m):avg:system.cpu.user{role:web} > 85"
        message: "CPU usage is above 85% on {{host.name}}"
        tags:
          - "team:platform"
          - "env:production"

    - name: List all monitors
      stevefulme1.datadog.monitor_info:
      register: monitors

    - name: Show monitor count
      ansible.builtin.debug:
        msg: "Found {{ monitors.monitors | length }} monitors"
```

## Included Modules

| Module | Description |
|--------|-------------|
| `config_index` | Manage log index configurations |
| `config_index_info` | Retrieve log index information |
| `dashboard` | Manage dashboards |
| `dashboard_info` | Retrieve dashboard information |
| `downtime` | Manage scheduled downtimes |
| `downtime_info` | Retrieve downtime information |
| `metric` | Submit custom metrics |
| `metric_info` | Retrieve metric metadata |
| `monitor` | Manage monitors and alerts |
| `monitor_info` | Retrieve monitor information |
| `slo` | Manage Service Level Objectives |
| `slo_info` | Retrieve SLO information |
| `synthetic_test` | Manage Synthetic tests |
| `synthetic_test_info` | Retrieve Synthetic test information |
| `synthetic_variable` | Manage Synthetic global variables |
| `synthetic_variable_info` | Retrieve Synthetic variable information |
| `user` | Manage user accounts |
| `user_info` | Retrieve user information |

## Community

- [Contributing](CONTRIBUTING.md) - How to contribute to this project
- [Code of Conduct](CODE_OF_CONDUCT.md) - Contributor Covenant Code of Conduct
- [Security Policy](SECURITY.md) - How to report security vulnerabilities
- [License](COPYING) - GPL-3.0
