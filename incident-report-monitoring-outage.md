# Incident Report: 15-Day SIEM Outage in My Home SOC

| | |
|---|---|
| **Date found** | December 22, 2026 |
| **Environment** | Windows 11 PC, Wazuh in Docker (manager, indexer, dashboard), Wazuh agent on the PC |
| **Severity** | High: no SIEM monitoring for about 15 days |
| **Status** | Resolved, with follow-up items open |

## Summary

A level 12 Wazuh alert reported that my agent's event queue had overflowed. I traced it to a larger problem: the Wazuh containers had been stopped for 15 days, and the overflow was most likely the backlog arriving when they came back. I restored monitoring, made it start with the PC, and confirmed the fix with a restart. I also found and reduced two logging gaps.

I found no evidence of compromise. I can't rule it out for the whole period, because some logs from that time no longer exist.

## Timeline (Eastern Time)

| Time | Event |
|---|---|
| Dec 7, 10:53 AM | All three Wazuh containers stop within seconds of each other |
| Dec 22, 6:21 PM | Containers start. The queue reaches 90% within 35 seconds, then floods |
| 6:22 PM | Queue recovers. My scan flags the level 12 alert |
| 6:29 PM | Queue size raised from 5,000 to 20,000 events |
| About 6:35 PM | PC restarted to test the fix |
| 6:42 PM | All three containers confirmed running after the restart |
| 6:59 PM | Sysmon turned on and connected to Wazuh |
| 7:07 PM | PowerShell Script Block Logging turned on and connected to Wazuh |
| 7:08 PM | Final scan: no urgent alerts, every check completed |

## Investigation

1. **Lined up the times.** Wazuh rules 202, 203, 204 and 205 all fired within about a minute of the server starting. That pointed to a startup backlog, not an attack.
2. **Looked for missing data.** The two newest Wazuh alert files were from December 7 and December 22, with nothing in between.
3. **Confirmed the outage.** `docker inspect` showed when each container stopped and started. The restart policy was `always`, so Docker itself had most likely not been running.
4. **Checked other evidence.** The Windows Security log was limited to 20 MB and only went back to December 18, so sign-ins and account changes before then could not be reviewed.

## Root cause

Docker Desktop was not starting when I signed in, so Wazuh never started either. Nothing was set up to tell me that monitoring had stopped.

## Fixes

| Problem | Fix | How I checked it |
|---|---|---|
| Wazuh did not start with the PC | Set Docker Desktop to start at sign-in | Restarted the PC and confirmed all containers were running |
| Agent queue overflow | Raised the queue to 20,000 events | Agent reconnected, and the overflow did not repeat after the restart |
| Short Security log history | Raised the limit from 20 MB to 200 MB | To be confirmed as history builds up |
| No record of what starts a program | Turned on Sysmon | Traced a test program to its parent process |
| No record of PowerShell activity | Turned on Script Block Logging | Test command recorded, and alerts appeared in Wazuh |

## Alerts investigated

| Alert | Finding | Evidence |
|---|---|---|
| User account changed | Likely benign | Made by the computer's own system account around startup and sign-in. No password resets or disabled accounts |
| `SecEdit.exe` in a suspicious location | False positive | The same command is in Wazuh's own CIS benchmark policy file |
| Discovery activity | False positive | `net.exe` was started by the Wazuh agent |
| Command prompt started by a web browser | Benign | The command line showed a browser extension connecting to its desktop app |

## What is still open

- **Sysmon does not record PowerShell starting on this PC.** I tested it with my configuration and with the default settings, and both missed it. Script Block Logging partly covers this: it shows what PowerShell ran, but not what started it.
- **Nothing alerts me when Wazuh goes offline.** This is the most important next step, because it is why the outage lasted 15 days.
- **Wazuh runs on the same PC it monitors.** If that PC is compromised or turned off, monitoring is lost too.
- **Two failed sign-ins from the PC itself** still need a cause.

## Lessons learned

- A SIEM needs monitoring too. "No alerts" can mean nothing happened, or that nothing was watching.
- Test new tools before trusting them. A simple test showed that Sysmon was missing PowerShell.
- Trace an alert to its parent process and command line before deciding whether it is real.

## Tools

Wazuh, Docker, Sysmon, PowerShell, Windows Event Logs, Python. I used Claude, an AI assistant, to help write the scripts and sort findings. I ran each check and approved each change myself.
