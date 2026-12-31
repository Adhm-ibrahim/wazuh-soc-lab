# Wazuh + Sysmon SOC Home Lab

A small detection lab built to answer one question: can I detect a real technique end to end, or did I only install a SIEM?

Three virtual machines on an isolated network. Three detection rules of my own. Three attacks simulated from an attacker box. Every rule was verified by watching it fire on live telemetry, with the process, the command line and the host attached to the alert.

## Architecture

| Host | Role | Notes |
|---|---|---|
| Ubuntu Server 26.04 | Wazuh 5.0 manager and dashboard | Managed over SSH from the host laptop |
| Windows 10 | Monitored endpoint | Wazuh agent `001` plus Sysmon for process and command-line telemetry |
| Kali Linux | Attacker | Used to simulate each technique |

All three sit on a host-only VMnet1 network, so no lab traffic reaches the internet.

## Detections

| # | Technique | MITRE ATT&CK | What the rule looks for |
|---|---|---|---|
| 1 | Encoded PowerShell | T1059.001 | PowerShell launched with an encoded command |
| 2 | Service creation | T1543.003 | A new service created through `sc.exe` |
| 3 | Run key persistence | T1547.001 | A new value written under the Run key |

Each rule was triggered deliberately from the Kali box. All three fired at **High** severity.

What made the alerts usable was not the rule text but the fields attached to them: the process name, the full command line, and the host. Without the command line you know something ran; with it you know what ran.

## Evidence

Screenshots are in [`screenshots/`](screenshots).

1. `01-dashboard.jpeg` - Wazuh dashboard with the Windows endpoint enrolled and active
2. `02-agents.jpeg` - the agent list showing `win10-lab`
3. `03-alerts-high.jpeg` - the three alerts at High severity
4. `04-rule-definition.jpeg` - one of the custom rules
5. `05-alert-detail.jpeg` - an alert showing process, command line and host
6. `06-attack-from-kali.jpeg` - the simulated attack from the Kali box

## Known limitation

The first version of the rules did not look at the parent process. That is a false-positive generator: a legitimate administrator action can match the same pattern as an attacker action.

The fix, which is the next change to this lab, is to add `ParentImage` conditions and path filters so the rule describes a behaviour rather than a single command.

## Next steps

- Add parent-process and path conditions to all three rules
- Raise the rule count from three to a broader set covering credential access and lateral movement
- Write the incident report for one simulated attack as a full analyst narrative

## Why this lab exists

I am a SOC analyst in training. Course material teaches what a technique is; building this taught me what it looks like in a log, and how much context an alert needs before it is worth waking someone for.
