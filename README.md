# Enterprise Python Network Automation

**Author:** Jalen Gray  
**Status:** Planned — implementation and validation pending

## Project overview

This portfolio project extends an existing GNS3 enterprise network with Python-based automation. The objective is to reduce repetitive administration, improve configuration consistency, monitor network health and troubleshoot infrastructure using repeatable workflows.

The existing network is the baseline; the automation phases build on it without requiring a new topology each week. Existing networking features are distinct from automation work that has yet to be completed.

## Lab environment

- GNS3 enterprise topology with Cisco routers and switches
- Python 3 and an isolated virtual environment
- SSH management access from the automation workstation
- Existing VLANs and trunks, inter-VLAN routing, OSPF, ACLs, DHCP, NAT, STP, EtherChannel, HSRP, Syslog/SNMP, DMZ and guest segmentation
- Tools introduced progressively: Netmiko, TextFSM, PyYAML, PySNMP, logging, pathlib, ipaddress and difflib; NAPALM where supported

Add a sanitized GNS3 topology screenshot here after verifying the baseline. Device models, software versions and management addresses must be recorded from the actual lab; examples below are placeholders.

## Project roadmap

| Phase | Project | Deliverable | Status |
|---|---|---|---|
| 01 | Device inventory | SSH inventory and JSON report | Planned |
| 02 | Configuration backups | Timestamped backups and manifest | Planned |
| 03 | VLAN deployment | Validated, repeatable VLAN changes | Planned |
| 04 | VLAN and trunk auditing | Expected-versus-actual compliance report | Planned |
| 05 | OSPF verification | Neighbor and route health report | Planned |
| 06 | OSPF troubleshooting | Fault detection and diagnostic report | Planned |
| 07 | ACL management | Reviewed ACL deployment and rollback plan | Planned |
| 08 | ACL security auditing | Policy and segmentation test report | Planned |
| 09 | SNMP monitoring | Interface and device metrics | Planned |
| 10 | Network health alerts | Threshold-based monitoring and logs | Planned |
| 11 | Configuration drift | Baseline comparison and compliance report | Planned |
| 12 | Enterprise capstone | Integrated automation toolkit | Planned |

## Repository structure (planned)

```text
Python-Network-Automation/
├── README.md
├── requirements.txt
├── .gitignore
├── inventory/
│   └── devices.example.json
├── labs/
│   ├── 01-network-inventory/
│   ├── 02-configuration-backup/
│   ├── 03-vlan-deployment/
│   ├── 04-vlan-audit/
│   ├── 05-ospf-verification/
│   ├── 06-ospf-troubleshooting/
│   ├── 07-acl-management/
│   ├── 08-acl-audit/
│   ├── 09-snmp-monitoring/
│   ├── 10-network-health/
│   ├── 11-configuration-drift/
│   └── 12-enterprise-capstone/
├── scripts/
├── tests/
└── screenshots/
```

## Phase 01 — Automated network inventory

### Business scenario

The infrastructure team needs a repeatable inventory of managed routers and switches. Replace manual device-by-device checks with a Python script that connects over SSH, collects operational information and reports unreachable devices without stopping the entire run.

### Prerequisites

Verify management IP reachability and SSH login manually. Use a dedicated lab account authorized for read-only show commands. Verify device SSH host keys through the console or another trusted channel and add them to the workstation's known_hosts file before running the script. Confirm that the chosen Netmiko device type matches the actual image. The example assumes Cisco IOS or IOS XE.

### 1. Prepare the Python environment

```bash
python -m venv .venv
```

Activate on Windows PowerShell with `.\.venv\Scripts\Activate.ps1`, or on Linux with `source .venv/bin/activate`.

```bash
python -m pip install netmiko
python -m pip freeze > requirements.txt
```

Create `.gitignore`:

```gitignore
.venv/
__pycache__/
.env
inventory/devices.json
output/
backups/
*.log
```

### 2. Define the device inventory

Save this as `inventory/devices.example.json`. Copy it to `inventory/devices.json` and replace the example addresses with actual lab management IPs. Do not commit the private copy.

```json
[
  {"name": "R1", "host": "192.0.2.10", "device_type": "cisco_ios"},
  {"name": "SW1", "host": "192.0.2.11", "device_type": "cisco_ios"}
]
```

### 3. Build the inventory script

Save as `labs/01-network-inventory/collect_inventory.py`. Run from the repository root. The script prompts for credentials rather than storing them in source code. This example assumes the same read-only credentials on all listed devices; adapt if needed.

```python
import json
from datetime import datetime, timezone
from getpass import getpass
from pathlib import Path

from netmiko import ConnectHandler
from netmiko.exceptions import NetmikoAuthenticationException, NetmikoTimeoutException
from paramiko.ssh_exception import SSHException


def main():
    devices = json.loads(Path("inventory/devices.json").read_text())
    username = input("SSH username: ")
    password = getpass("SSH password: ")
    results = []

    for device in devices:
        record = {"name": device["name"], "host": device["host"]}
        try:
            with ConnectHandler(
                host=device["host"],
                device_type=device["device_type"],
                username=username,
                password=password,
                ssh_strict=True,
                system_host_keys=True,
                conn_timeout=10,
            ) as connection:
                record["prompt"] = connection.find_prompt()
                record["version"] = connection.send_command("show version")
                record["interfaces"] = connection.send_command(
                    "show ip interface brief"
                )
                record["status"] = "collected"
        except (NetmikoAuthenticationException, NetmikoTimeoutException,
                SSHException, OSError) as exc:
            record["status"] = "failed"
            record["error_type"] = type(exc).__name__
        results.append(record)
        print(f'{record["name"]}: {record["status"]}')

    output = Path("output")
    output.mkdir(exist_ok=True)
    report = {"collected_at": datetime.now(timezone.utc).isoformat(),
              "devices": results}
    (output / "inventory.json").write_text(json.dumps(report, indent=2))
    return 1 if any(r["status"] == "failed" for r in results) else 0


if __name__ == "__main__":
    raise SystemExit(main())
```

### 4. Execute and validate

```bash
python labs/01-network-inventory/collect_inventory.py
python -m json.tool output/inventory.json
```

Compare the collected output with manual device commands:

```text
show version
show ip interface brief
```

| Test | Expected result | Actual result |
|---|---|---|
| Valid SSH credentials and reachable device | Device marked collected | Pending |
| Compare interface output to CLI | Output matches current device state | Pending |
| Unreachable test device | Failure recorded; remaining devices processed | Pending |
| Invalid credentials on disposable test account | Authentication failure recorded | Pending |
| JSON validation | Report parses successfully | Pending |

Inspect command output for CLI authorization or invalid-command errors; a successful SSH connection alone does not prove all commands succeeded. Extend the script to flag these errors as a coding challenge.

### 5. Troubleshooting tickets

| Symptom | Diagnosis | Resolution and verification |
|---|---|---|
| SSH connection times out | Check GNS3 links, management IP, route and TCP port 22 | Restore lab connectivity and rerun |
| Authentication fails | Check account and SSH authorization using console access | Correct credentials; avoid repeated attempts that trigger lockouts |
| Host key rejected | Compare fingerprint with trusted device console | Update known_hosts only after verifying identity |
| CLI output invalid | Check device type, OS and command authorization | Correct driver or command; compare manual output |

Use a disposable inventory entry or isolated lab device for failure tests. Do not disable management access on the only reachable device.

### 6. Independent challenges

- Add device hostname, software version and uptime as structured fields using supported parsers.
- Add a summary of successful and failed devices.
- Validate inventory schema before connecting and reject duplicate device entries.
- Add unit tests for report generation using mocked device responses.

### 7. Evidence to capture

Add actual sanitized terminal output and two or three screenshots: successful inventory run, failure handling, and JSON report. Do not publish serial numbers, private management details, credentials or raw configuration secrets.

## Phases 02–12 — Progressive implementation plan

Each phase reuses the inventory and connection workflow from Phase 01. Detailed scripts and implementation instructions will be added as the weekly assignments are delivered.

| Phase | Implementation objective | Validation | Troubleshooting exercise |
|---|---|---|---|
| 02 | Collect running configurations into protected timestamped backups | Verify manifest, file integrity and completeness | Simulate failed collection or unavailable output directory |
| 03 | Read desired VLANs from structured data; preview changes before deployment | Compare `show vlan brief` before/after; rerun without duplicate changes | Invalid VLAN input or unsupported switch command |
| 04 | Compare VLAN membership and trunk allowances against approved baseline | `show interfaces trunk` and `show vlan brief` | Missing allowed VLAN on isolated test trunk |
| 05 | Parse OSPF neighbors and expected routes | `show ip ospf neighbor` and `show ip route ospf` | Missing expected adjacency or route |
| 06 | Correlate OSPF interface and neighbor diagnostics | Restore expected adjacency and test connectivity | Area or timer mismatch on isolated link |
| 07 | Generate and review ACL changes from YAML policy | Check ACL order, attachment and permitted/denied flows | Incorrect rule order or direction |
| 08 | Audit ACLs against approved segmentation policy | Test IT, guest and DMZ access according to actual policy | Detect an overly permissive rule |
| 09 | Poll interface counters and uptime using SNMPv3 where supported | Compare polled values to CLI; handle counter resets | Unreachable agent or authentication failure |
| 10 | Generate health alerts for failed polls, interface errors and sustained utilization | Simulate threshold crossing and recovery | Missing samples or counter wrap/reset |
| 11 | Normalize and compare approved configuration baselines | Detect controlled drift without changing devices | Unexpected VLAN or ACL change |
| 12 | Integrate inventory, backups, auditing, monitoring and reporting | End-to-end tests and recovery demonstration | Multi-fault incident in isolated topology |

## Change management and security

Before configuration-changing phases, capture a verified backup and GNS3 snapshot where supported, review the proposed commands, identify affected interfaces and services, and prepare a device-specific rollback. Test on an isolated device first. Preserve console access. Do not automatically remediate configuration drift without explicit review. Use SSH and preferably SNMPv3 authPriv; never commit passwords, SNMP secrets, private keys or unsanitized backups. Record actual test outcomes, including failures.

## Weekly documentation template

Use this structure in each lab's README and link it from the master README once the file exists.

```markdown
# Phase XX — Project name

## Status
Planned / In progress / Completed

## Business scenario and objective
## Prerequisites and baseline
## Implementation steps and commands
## Python script and design decisions
## Validation tests (expected vs actual)
## Troubleshooting (symptom, diagnosis, root cause, fix, verification)
## Rollback and security considerations
## Screenshots and sanitized output
## Lessons learned and next phase
```

## Completion criteria

- [ ] Inventory and SSH connectivity verified
- [ ] Configuration backups validated
- [ ] VLAN deployment and auditing tested
- [ ] OSPF monitoring and troubleshooting tested
- [ ] ACL policy and segmentation verified
- [ ] SNMP monitoring and alerting validated
- [ ] Configuration drift detected and documented
- [ ] Capstone tested end to end
- [ ] Repository reviewed for secrets and reproducibility

## Career relevance

Skills targeted: Python, Cisco IOS automation, SSH, structured data, routing and switching, configuration management, network monitoring, troubleshooting, Git and technical documentation.

Example resume bullet **after successful completion**: Developed a Python-based network automation toolkit for a GNS3 enterprise environment, implementing device inventory, configuration backups, VLAN and OSPF validation, ACL auditing and SNMP monitoring with documented troubleshooting and verification workflows.

Interview preparation: explain how SSH authentication differs from authorization, how to make changes idempotent, how to detect OSPF adjacency faults, why ACL order matters, and how to validate an SNMP counter-based alert.

## Project status and limitations

This README is a planned implementation guide, not evidence of completed automation. Scripts and expected outcomes must be tested against the actual GNS3 images and management topology. Later phases are intentionally outlined rather than presented as completed projects.
