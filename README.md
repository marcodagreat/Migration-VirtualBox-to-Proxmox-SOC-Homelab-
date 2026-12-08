# Migration-VirtualBox-to-Proxmox-SOC-Homelab-
**Repository name**   `virtualbox-to-proxmox-soc-homelab`  **GitHub description**   Migrated my cybersecurity homelab from two VirtualBox hosts to one Proxmox VE server. Documented VM imports, networking fixes, lessons learned, and how I verified Windows and Linux telemetry in Splunk after the move.


# Cybersecurity Homelab Migration from VirtualBox to Proxmox

I moved my cybersecurity lab from a two-host VirtualBox setup to a dedicated Proxmox VE server. My goal was to make the lab easier to operate, preserve the Splunk monitoring I had already built, and leave room for new workloads. The migration gave me a chance to practice importing and rebuilding systems, troubleshooting connectivity, and checking whether the security telemetry still reached the SIEM.

<img width="2268" height="4032" alt="IMG_4254" src="https://github.com/user-attachments/assets/157c03dc-7bfa-44e9-a2bf-3f083929dbaf" />


*My workstation during the transition, with Proxmox on the main monitor and VirtualBox on the laptop.*

<img width="1373" height="785" alt="Screenshot 2026-12-08 102210" src="https://github.com/user-attachments/assets/b989104a-d47d-462d-b7a3-ac281f0e6687" />


*The migration at a glance. The blue arrow shows the Windows and Linux telemetry path into Splunk.*

## Systems in the Proxmox lab

| System | Role | Migration or build |
| --- | --- | --- |
| Windows endpoint | Domain-joined workstation with Sysmon and Splunk Universal Forwarder | Imported an existing VirtualBox disk and restored network connectivity. |
| Windows Server domain controller | Active Directory and a second source of Windows security telemetry | Brought the existing server onto Proxmox and recovered normal sign-in. |
| Ubuntu web server | Linux guest for web-service experiments | Brought the workload onto Proxmox as part of the seven-VM lab. |
| Ubuntu management client | Administrative access inside the virtual range | Set up an Ubuntu client to reach and manage the range firewall. |
| Kali Linux | Generates controlled test activity for detection exercises inside the lab | Brought the test workload onto Proxmox. |
| Splunk Enterprise on Ubuntu | Central collection, search, and SOC dashboards | Built an Ubuntu VM from installation media and re-established log collection. |
| pfSense virtual firewall | Routing and segmentation within the cyber range | Set up a virtual firewall and re-established the range’s separation from the home network. |
| Dedicated Ubuntu AI server | Reserved for a follow-up local AI project | Added after the migration as a new workload. |

<img width="3344" height="2106" alt="Lab Network Topology drawio" src="https://github.com/user-attachments/assets/ad8922ae-f06f-4a15-9ce6-381403683d6f" />


*The cyber-range portion of my original topology. It shows how I grouped the lab roles around the virtual pfSense firewall.*

## How I migrated the lab

1. **Prepare the Proxmox host.** I installed Proxmox VE on the dedicated server, retained its VM storage configuration, and set up the host’s management networking.
2. **Rebuild the virtual networking.** I mapped guests to the appropriate Proxmox bridges and used the pfSense VM to keep cyber-range traffic segmented. I set up the Ubuntu management client so I could reach the firewall from inside the range.
3. **Transfer and import reusable disks.** For disk-based moves, I staged the VirtualBox VDI on the Proxmox host with SCP, then imported it into VM storage with `qm importdisk`. I attached the imported disk to the destination VM, set its boot order, and booted the guest from its Proxmox-managed disk.
4. **Bring the guests and their services online.** I restored connectivity on the imported Windows endpoint, brought the domain controller back into normal service, and rebuilt the Splunk server on Ubuntu.
5. **Validate before clearing staging storage.** I checked that imported guests booted from their managed disks and that their expected services were reachable. After a successful import and verification, I could remove the temporary VDI from the host’s staging area and reclaim space on the system drive. I took snapshots of all seven range VMs after the migration.
6. **Verify the telemetry pipeline.** I generated test events, checked that Windows and Ubuntu records reached Splunk, and confirmed that a failed Windows login appeared in the SOC dashboard.

## Migration challenges and how I resolved them

| Challenge | How I diagnosed and resolved it | What I verified |
| --- | --- | --- |
| SCP reported that the VirtualBox disk file could not be found. | The error pointed to the local source path. I had used a placeholder in the command, so I located the VDI on the Windows machine and used its actual path. | The disk reached the Proxmox host and could be imported into VM storage. |
| The imported Windows endpoint booted with no network connectivity. | With the guest already booting from its disk, I focused on the virtual network adapter. I corrected the driver in Windows so it could use that adapter. | The endpoint regained connectivity, and its Splunk Universal Forwarder was sending logs. |
| Proxmox package updates failed with a name-resolution error. | The error led me to the host’s DNS settings. I found a stale resolver entry from the previous network setup and updated it. | Name resolution recovered and package updates succeeded. |
| The new Ubuntu Splunk VM needed working network connectivity. | I corrected the guest’s Netplan configuration to match its Proxmox network connection. | The rebuilt Splunk instance received events from both Windows systems. |
| The domain controller’s sign-in failed during recovery. | I checked Directory Services Restore Mode as part of diagnosing the sign-in problem, then retried sign-in during normal operation. | Normal sign-in succeeded, and the domain controller later appeared in Splunk as a log source. |
| Ubuntu guest integration needed attention after the move. | I installed the QEMU guest agent in Ubuntu and checked its service status. | The guest agent was active. |
| Linux telemetry was missing from the endpoint index I checked. | I broadened the search to Splunk’s `main` index and looked for an authentication event from the Ubuntu host. | I found a failed `sudo` authentication event, confirming Linux log collection. |

## What I verified in Splunk

| Check | What I observed |
| --- | --- |
| Windows forwarding | Both the Windows endpoint and the domain controller continued sending logs to Splunk after the move. |
| Windows failed sign-in | A controlled failed login appeared in the SOC dashboard. Windows Security Event ID 4625 is the failed-logon event used in the detection. |
| Ubuntu authentication logs | I found a failed `sudo` authentication event in Splunk’s `main` index. Checking the index directly helped verify Linux collection alongside the Windows dashboard checks. |


<img width="1641" height="988" alt="Screenshot 2026-12-08 094216" src="https://github.com/user-attachments/assets/8df92eda-0c4f-4ce1-b82f-d85e75d7d006" />



*The Splunk overview brings authentication and reconnaissance into one dashboard. I used the failed-logon view to check that a controlled Windows test reached the dashboard after the move. The displayed totals reflect the dashboard’s search windows.*

<img width="1660" height="997" alt="Screenshot 2026-12-08 094257" src="https://github.com/user-attachments/assets/58e4a839-b424-46a2-ad17-2fd53d3641e6" />


*The timelines show how I compare activity by time and source. Source labels are anonymized.*

The lab’s existing network and authentication detections also gave me a reference for what to look for during validation. I had used controlled reconnaissance to review Sysmon Event ID 3 network connections and Windows authentication exercises to investigate failed sign-ins. For this migration, the clearest evidence was seeing fresh events arrive from multiple sources and a known test event surface in the dashboard.

<img width="1664" height="981" alt="Screenshot 2026-12-08 094351" src="https://github.com/user-attachments/assets/cfb1384e-f57f-4acb-b7fe-47395f4bb413" />


*These historical lab examples show how the dashboard groups repeated authentication events into investigation leads. I review the underlying events before treating a correlation as a confirmed incident.*

<img width="1625" height="913" alt="Screenshot 2026-12-08 094521" src="https://github.com/user-attachments/assets/7cdb675d-8225-4866-ae9b-525f57f72c1a" />


*The mapping panel shows the telemetry behind each detection, including Sysmon Event ID 3 for network connections and Windows Security Event IDs 4625 and 4624 for failed and successful logons. The events-by-host panel uses generic role labels.*

## Hardware and performance

The new host has 64 GB of RAM, an NVMe system drive, and two SSDs for VM storage. The main improvement is headroom. A single dedicated host has room for the domain controller, endpoints, and Splunk, with separate storage for the host OS and guest disks. Proxmox also gives me one place to manage guest resources, virtual networking, snapshots, and VM consoles. That makes it easier to troubleshoot a guest and check whether its resource allocation fits the workload.

I assessed the upgrade by the workloads I could host and the services I could verify. A timed comparison of boot times, disk throughput, and Splunk search performance would require a matched VirtualBox baseline.

## Lessons learned

- **Use the error to decide what to check next.** The SCP error identified the source path, the Windows boot narrowed the problem to connectivity, and the package update error pointed to DNS. Each clue gave me a specific place to start.
- **Keep a recovery path until the workload is proven.** I checked the boot disk, connectivity, and expected services before clearing temporary disk copies. For a future migration, I’d write those checks down for each VM before transferring it.
- **Test the service the way you use it.** I generated fresh authentication events, searched for them in Splunk, and checked the dashboard. Finding the Ubuntu event in a different index also taught me to verify where a source lands before treating an empty search as an ingestion failure. This was the same habit I rely on in production supervision when verifying a process after a change.

I’ve worked on this project while balancing a full-time supervisory role, cybersecurity coursework, and family responsibilities. The hardware was a financial investment. The larger commitment was making time to work through transfer errors and connectivity issues, test fixes, and document the evidence. As I work toward my first cybersecurity opportunity, this project gives me a way to build experience and show how I work through problems.
