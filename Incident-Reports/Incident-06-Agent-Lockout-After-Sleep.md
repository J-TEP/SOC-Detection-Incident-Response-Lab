# Incident Report: Suspicious Agent Enrollment Traced to a Monitoring Lockout

| | |
|---|---|
| **Date found** | December 23, 2026 |
| **Environment** | Windows 11 PC, Wazuh in Docker (manager, indexer, dashboard), Wazuh agent and Sysmon on the PC |
| **Severity** | Medium: the PC was awake but not monitored for about 24 minutes |
| **Status** | Resolved. Automatic fix passed a short sleep test. Overnight check pending |

## Summary

The Wazuh manager logged requests to enroll a new agent from an address I did not expect. I treated it as a possible unknown device until I could prove where it came from. The requests were from my own PC. Its agent had lost contact with the manager after the PC woke from sleep, and it was trying to register again.

Restarting the manager fixed the connection. I then set up an automatic restart after each wake. My first version of that fix was blocked by my antivirus, so I replaced it with a simpler one instead of adding an exclusion. Testing then showed that the replacement did not work either, because Windows could not find Docker. I corrected it and confirmed it with a real sleep and wake.

I also closed three gaps: an alert that tells me when monitoring stops, a tuned rule for a recurring false positive, and agent ports that only accept connections from the PC itself.

I found no evidence of compromise.

## Timeline (Eastern Time)

| Time | Event |
|---|---|
| 4:11 AM | Last agent check-in, seconds before the PC goes to sleep |
| 1:41 PM | PC wakes |
| 1:43 PM | Agent's connection to the manager is refused |
| 1:44 PM | First enrollment request, rejected as a duplicate name |
| 1:50, 1:56 and 2:01 PM | Three more requests, all rejected |
| 2:02 PM | Agent restarted. It still cannot connect |
| 2:05 PM | Manager restarted. The agent reconnects with its existing key |
| 2:44 PM | Norton blocks my first automatic fix |
| About 2:48 PM | PC restarted so Norton can finish the quarantine |
| 2:52 PM | Agent confirmed active and the replacement fix installed, but not yet tested |
| 2:53 PM | Full scan. Three level 12 alerts to investigate |
| 2:58 PM | All three closed as false positives |
| 3:01 PM | First test of the replacement fix fails: Windows cannot find Docker |
| 3:04 PM | Task corrected with Docker's full path. Manual test passes |
| 3:07 PM | PC put to sleep to test the wake trigger |
| 3:12 PM | PC wakes |
| 3:14 PM | Task runs by itself and restarts the manager |
| 3:16 PM | Agent confirmed active |
| 3:21 PM | Offline alert installed |
| About 3:25 PM | Custom rule for the `svchost.exe` and `dllhost.exe` false positives goes live |
| About 3:40 PM | Agent and syslog ports limited to the PC itself |
| 3:44 PM | Offline alert reinstalled after its log exposed a bug |
| 3:58 PM | Outage test: the alert's check finds the agent stopped |
| 4:03 PM | Popup warns that the PC is not monitored |
| 4:08 PM | Agent running again. Popup confirms monitoring is back |

## Investigation

1. **Questioned the source address.** The requests came from Docker's internal gateway. Docker Desktop can hide the real sender behind that address, so it could not tell me which device was asking.
2. **Checked the agent name.** The name matched my PC, but an agent chooses its own name, so that was not proof.
3. **Matched both sides.** My PC's agent log showed it requesting a key at the same seconds the manager logged the requests. That confirmed the source.
4. **Ruled out other causes.** The manager's connection service was running, and it had logged no wrong-key or invalid-ID errors.
5. **Found the trigger.** Windows power events showed sleep at 4:11 AM and wake at 1:41 PM, which matched the last check-in and the start of the errors.

## Root cause

The connection between the agent and the manager did not recover after about 9.5 hours of sleep. The agent then tried to enroll again, but the manager refused because an agent with that name already existed and had not been disconnected long enough to be replaced.

I confirmed that the failure followed the sleep and that restarting the manager cleared it. I did not confirm whether the stuck part was the manager's connection service or Docker's networking.

## Fixes

| Problem | Fix | How I checked it |
|---|---|---|
| Agent could not connect | Restarted the Wazuh manager | Agent status changed to Active, and its log showed a new connection |
| Could happen after any long sleep | Scheduled task restarts the manager 2 minutes after each wake | Put the PC to sleep for about 6 minutes. The task ran 2 minutes after wake with no errors, only the manager restarted, and the agent was active |
| Nothing warned me when monitoring stopped | A check every 5 minutes reads the agent's own status on the PC and shows a popup if it is not connected | Stopped the agent on purpose. The popup came on the second failed check, and one recovery message followed |
| Repeated level 12 false positives | Custom Wazuh rule lowers them to level 3 only when the parent is blank and the path and arguments are normal | New `svchost.exe` events came in at level 3. The `dllhost.exe` half has not been triggered yet |
| Other devices could reach the agent enrollment port | Limited the agent and syslog ports to the PC itself | Checked the published ports, and the agent stayed active |

### The first fix set off my antivirus

My first version was a PowerShell script started by a scheduled task, with a hidden window and the execution policy bypassed. Norton blocked it as suspicious behavior. The script was harmless, but malware often uses the same combination.

I left it quarantined, removed its scheduled task, and replaced it with a task that runs a single Docker command. I did not turn off protection or add an exclusion. The trade-off is that the manager now restarts after every wake, even when nothing is wrong, which should leave a short gap each time.

### The second fix looked ready but did not work

Windows listed the new task as "Ready," but my first test failed with a "file not found" error. The task could not find the `docker` command without its full path. I would not have known until the next lockout if I had only checked that the task existed.

### The offline alert had a bug too

The first version sent a false "monitoring is back" message every 5 minutes. Its log showed recoveries with no alert before them, which should be impossible. Blank dates were being read back as real ones. I had the script fixed, then ran a full outage test instead of trusting the test popup.

## Alerts investigated

These came up in the scan after the fix.

| Alert | Finding | Evidence |
|---|---|---|
| Suspicious process: `svchost.exe` (level 12) | False positive | Sysmon left the parent name blank, so Wazuh could not recognize it as normal. The parent process ID belonged to `services.exe`, and the file path and arguments were normal |
| Suspicious process: `dllhost.exe` (level 12) | False positive | Same cause. The parent process ID belonged to `svchost.exe` |
| Application Compatibility Database launched (level 12) | False positive | Started by `svchost.exe` with arguments that match routine Windows maintenance |
| `netsh` used to add a firewall rule (level 10) | Benign | My motherboard software re-added its own rules. Its ports only accept connections from the PC itself |

## What is still open

- **Overnight check.** The short test proved that the task runs after a wake. It did not recreate the original lockout, which followed about 9.5 hours of sleep, so I still need to confirm the agent recovers after a full night.
- **Failed `guest` sign-ins from the PC itself.** They fail because the Guest account is disabled. They happen at about 4:26 PM most days, and sometimes within a minute of my VPN connecting. I suspect my antivirus's network scanner. I now record file-sharing connections in Sysmon so I can name the program.
- **Wazuh still runs on the PC it monitors.** If that PC is compromised or turned off, monitoring is lost too.

## Lessons learned

- "Running" does not mean "working." The manager reported that its services were running while the agent was locked out, and my scheduled task said "Ready" when it could not run.
- An IP address or agent name alone does not prove where a request came from. Matching logs from both sides does.
- When a security tool blocks a fix, look for a safer fix before adding an exclusion.
- Test monitoring after sleep, not only after a restart.
- Test alerts by causing the real problem. A test popup proved only that a window could open.
- Tune a noisy rule narrowly. Turning it off would hide real attacks.

## Tools

Wazuh, Docker, Sysmon, PowerShell, Windows Event Logs, Windows Task Scheduler, Norton. I used Claude, an AI assistant, to help write commands and interpret the logs. I ran each command myself.
