# Incident Report: Wazuh Vulnerability Feed Corruption, Patch Verification and Threat Hunt

| | |
|---|---|
| **Author** | Enrique Castro |
| **Dates** | December 30–31, 2026 (all times US Eastern) |
| **Environment** | Personal home lab: Wazuh 4.14.7 (single-node Docker), Windows 11 Pro endpoint, Sysmon |
| **Type** | Service incident, vulnerability remediation, threat hunt |
| **Result** | Service restored, one High-severity CVE patched, no threats found in the activity reviewed |

> Host names, user names, IP addresses and security product names have been removed or generalized. An AI assistant (Claude) was used for guidance during the investigation and to help draft this report. All commands were run, and results collected, by the author.

## 1. Summary

Wazuh logged an error that its vulnerability feed could not be updated. The logs traced it to a corrupted file in the local vulnerability database. The database was set aside and rebuilt, and automatic updates were confirmed working.

Once the feed was healthy, the scanner reported one High-severity finding on the endpoint: an outdated Microsoft Teams (CVE-2025-53783). It was patched and the fix was verified in Wazuh.

A threat hunt then reviewed 23 level-12 alerts and 4 failed sign-ins from the previous 24 hours. No malicious activity was found.

| Measure | Before | After |
|---|---|---|
| Vulnerability feed | Failing, database corrupted | Updating automatically |
| Known CVEs on the endpoint | 1 High | 0 |
| Level-12 alerts not yet reviewed | 23 | 0 |
| Failed sign-ins not yet explained | 4 | 0 |

## 2. Timeline

| Time | Event |
|---|---|
| **Dec 30**, 7:02 PM | Feed update fails with a database checksum mismatch |
| 7:03 PM | Fallback snapshot fails: `Failed to process the snapshot` |
| 7:05 PM | Wazuh stopped, corrupted database set aside, container restarted |
| 7:06 PM | Clean database unpacked, vulnerability scanner starts |
| 8:57 PM | Feed update begins, later interrupted |
| About 9:50 PM | PC is awake again after going to sleep |
| 9:52 PM | Manager container restarts and its services do not come back |
| 10:04 PM | Outage investigated after a "monitoring stopped" popup |
| 10:07 PM | Services started manually, endpoint reconnects |
| **Dec 31**, 12:00 AM | Incremental update fails, Wazuh falls back to a full snapshot |
| 12:15 AM | **Feed update completes** |
| 2:17 AM | Routine update completes on its own in about a minute |
| 2:56 AM | Microsoft Teams updated |
| 3:01 AM | Endpoint shows no vulnerability findings |
| 3:02–3:09 AM | Threat hunt |

## 3. Incident: corrupted vulnerability feed

### Evidence

```text
vulnerability-scanner: ERROR: Error updating feed: Error putting data:
  Corruption: block checksum mismatch ... in queue/vd/feed/126313.sst
content-updater: WARNING: Offset processing failed. Triggered a snapshot download.
content-updater: ERROR: Action for 'vulnerability_feed_manager' failed:
  Failed to process the snapshot.
```

### Analysis

- **Low disk space was the first theory, and it was ruled out.** The Docker volume was 4% full and the host drive had about 400 GB free.
- **The cause of the failure was a damaged database file.** The stored and computed checksums did not match.
- **The fallback failed for the same reason.** Wazuh tried to load the new snapshot into the damaged database.

What damaged the file was not established. An interrupted write, such as an unclean shutdown, is a common cause.

### Fix

The database was renamed instead of deleted, so the change could be undone.

```powershell
docker exec single-node-wazuh.manager-1 /var/ossec/bin/wazuh-control stop
docker exec single-node-wazuh.manager-1 sh -c "cd /var/ossec/queue && mv vd vd.bak && mv vd_updater vd_updater.bak"
docker restart single-node-wazuh.manager-1
```

### Second problem: monitoring outage

At 9:52 PM the manager container restarted. Docker reported it as `Up`, but no Wazuh services were running inside it. **Monitoring was down for about 15 minutes.**

| Check | Result | Meaning |
|---|---|---|
| Exit code | `0` | Clean stop, not a crash |
| Out of memory | `false` | Memory was not the cause |
| Docker restart count | `0` | Not Docker's automatic restart policy |
| Service logs | `SIGTERM` received | The services were told to stop |

Running `wazuh-control start` restored every required service. It also cleared leftover process ID files, which may be what blocked the automatic startup.

**Likely trigger: my own earlier fix.** In [Incident 06](Incident-06-Agent-Lockout-After-Sleep.md) I set up a scheduled task that restarts the manager 2 minutes after each wake. The PC had just woken from sleep, so the timing fits. I have not yet confirmed it in the task's history. That restart also interrupted the feed update, which had been running since 8:57 PM.

The offline alert built in Incident 06 is the likely source of the popup that revealed the outage.

### Verification

- Feed update completed at 12:15 AM, with a routine update completing at 2:17 AM
- All required services running and the endpoint reporting as `Active`
- One further error appeared at midnight (`key 'other' not found`). It was not corruption, and Wazuh recovered by itself with a full snapshot.

## 4. Vulnerability: CVE-2025-53783

| | |
|---|---|
| **Product** | Microsoft Teams for Desktop |
| **Issue** | Heap-based buffer overflow that can allow remote code execution |
| **Severity** | High (CVSS 7.5) |
| **Fixed in** | 25122.1415.3698.6812 |
| **Version found** | 24335.208.3315.1951 (vulnerable) |
| **Version after update** | 26334.1708.5530.6563 (patched) |

The dashboard first appeared to show 3,929 findings. Splitting them by agent showed that **3,928 belonged to a retired, offline lab VM** and only one belonged to the active endpoint. Checking which machine owned the findings kept the effort on the one that mattered.

![Findings split by agent: 3,928 on the retired lab VM and 1 on the active endpoint](../Investigations/Incident-07-Findings-By-Agent.png)

*All findings, split by agent. Computer names have been covered.*

![Active endpoint with 0 Critical and 1 High finding](../Investigations/Incident-07-Endpoint-One-High.png)

*The active endpoint before the fix: one High finding, Microsoft Teams.*

**Verification:** the installed version was confirmed, the agent was restarted to trigger a new inventory, and the endpoint then returned no vulnerability results.

## 5. Threat hunt

**Scope:** level 12 and higher alerts, plus failed sign-ins, on one endpoint over the previous 24 hours. Of 16,306 total alerts, most were low-level registry changes in two spikes 12 hours apart, consistent with Wazuh's scheduled integrity scan. Those were not reviewed one by one.

![Threat hunting overview with 16,306 alerts, 23 at level 12 or above and 4 authentication failures](../Investigations/Incident-07-Hunt-Overview.png)

*Starting point: 16,306 alerts, narrowed to 23 at level 12 or above and 4 failed sign-ins.*

![The 23 level-12 alerts](../Investigations/Incident-07-Level-12-Alerts.png)

*The 23 level-12 alerts, which came from three rules.*

### Results

| Alert | Count | Question asked | Evidence | Verdict |
|---|---|---|---|---|
| Application Compatibility Database launched (`sdbinst.exe`) | 18 | Is something using application shimming to persist? (T1546.011) | Same `-m -bg` command each time, run from System32, started by `svchost.exe`, about hourly, no `.sdb` file supplied | Benign |
| Suspicious Process: `dllhost.exe` | 3 | Is malicious code hiding behind a Windows process? (T1055) | Valid signatures; component IDs belong to VS Code, OneDrive and Notepad packages | Benign, but see tuning note |
| Suspicious Process: `smss.exe` | 2 | Is something posing as a core Windows process? (T1036) | Correct path, ran as SYSTEM, command line matches Windows creating a sign-in session | Likely benign |
| Failed `guest` sign-ins | 4 | Is someone trying default accounts over the network? (T1078.001) | Came from the endpoint's own address; account disabled; all blocked | Benign, very likely security software |

ATT&CK techniques are listed as the theories tested. None were observed.

**Count note:** the dashboard showed 23 level-12 alerts, but the raw logs held 20 for the same period. The three extras match the last alerts before a morning gap in activity, so they are probably duplicates sent again after a shutdown.

**Tuning note:** the custom rule from Incident 06 should lower `dllhost.exe` alerts to level 3 when the parent name is blank and the path and arguments are normal. These three alerts had a blank parent and normal paths but still came in at level 12. That half of the rule needs to be fixed and retested.

### Case study: the `guest` sign-ins

These were still an open question from Incident 06.

Four failed network sign-ins used the `guest` account. The source address looked like another device on the network.

1. **Identify the source.** The address belonged to the endpoint itself, so the PC was connecting to itself.
2. **Test the first theory.** A custom reporting script was suspected, but it had saved no reports at those times. Ruled out.
3. **Look for history.** A check saved on December 23 showed the same paired attempts since at least December 18. They appeared daily at about 4:26 PM and shortly after the installed security suite's VPN connected.
4. **Predict and test.** If the VPN was the trigger, it should have connected just before the 10:36 PM attempts. The Windows network log confirmed it.

| VPN connected | First `guest` attempt | Delay |
|---|---|---|
| Dec 20, 1:02:42 AM | 1:03:27 AM | 45 s |
| Dec 21, 2:01:28 AM | 2:02:15 AM | 47 s |
| Dec 23, 2:19:23 AM | 2:20:15 AM | 52 s |
| Dec 30, 10:35:36 PM | 10:36:28 PM | 52 s |

**Conclusion:** very likely the security suite testing whether the PC allows guest access. No log names the exact program, so this is a strong correlation and not proof.

## 6. Limitations

- The hunt covered one endpoint, 24 hours, high-severity alerts and failed sign-ins only.
- Wazuh shows events that match a rule, not everything that happens on a machine.
- Monitoring was down for about 15 minutes on December 30.
- "No findings" means no known CVE matched the installed software at that time.

## 7. Follow-up

| Action | Status |
|---|---|
| Rebuild the vulnerability database | Done |
| Patch Microsoft Teams | Done |
| Tune the `guest` alert narrowly: this PC's own address, `guest` only, blocked only | Proposed |
| Remove the retired VM from Wazuh | Proposed |
| Confirm in Task Scheduler that the wake task caused the 9:52 PM restart | Open |
| Change the wake task so it restarts the manager only when the agent is disconnected, then checks that services are running | Proposed |
| Fix and retest the `dllhost.exe` half of the custom tuning rule | Open |
| Hunt for new accounts, new services and unusual PowerShell use | Open |

## 8. Lessons learned

1. **A running container is not a healthy service.** Docker said `Up` while every Wazuh service was down.
2. **Make changes that can be undone.** Renaming the database kept a way back.
3. **Check who owns a finding before reacting to the number.** 3,929 findings came down to one that needed action.
4. **Severity is a starting point.** All 23 level-12 alerts turned out to be normal or likely normal activity once the command line, parent process and timing were checked.
5. **A fix can cause the next incident.** Restarting after every wake was a known trade-off in Incident 06. This time it likely interrupted an update and left monitoring down.
6. **Test the theory.** Predicting the VPN connection, then finding it in the logs, was stronger than settling for a plausible guess.

## Skills demonstrated

SIEM administration (Wazuh), Docker troubleshooting, log analysis, vulnerability management, Windows event and Sysmon analysis, PowerShell, alert triage, hypothesis-driven threat hunting, incident documentation

## References

- [Microsoft Security Response Center: CVE-2025-53783](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2025-53783)
- [Tenable: Microsoft Teams for Desktop < 25122.1415.3698.6812](https://www.tenable.com/plugins/nessus/250276)
