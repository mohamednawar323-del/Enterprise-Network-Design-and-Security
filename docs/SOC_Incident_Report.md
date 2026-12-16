# SOC-style Security Incident Report

**Analyst:** Mohamed Magdy Nawar  
**Environment:** Cisco Packet Tracer — controlled enterprise lab  
**Scope:** Network security event detection, containment and recovery; no production systems involved.

## Incident register

| ID | Observation | Detection source | Response / disposition |
|---|---|---|---|
| SOC-01 | Traffic from HR/Sales to protected Finance subnet | Router ACL counters and simulation packet drop | Deny policy enforced; confirm allowed access to internal server |
| SOC-02 | Unauthorized endpoint on SW-HR Fa0/1 | PSECURE_VIOLATION (2), ERR_DISABLE (4) | Port shutdown; reconnect original endpoint and recover port |
| SOC-03 | Unauthorized DHCP OFFER on SW-HR Fa0/4 | DHCP Snooping PDU drop | Offer discarded; restore legitimate DHCP and verify bindings |
| SOC-04 | Unexpected BPDU on SW-HR Fa0/4 | BLOCK_BPDUGUARD (2), ERR_DISABLE (4) | Port isolated; remove rogue switch and restore unused-port state |
| SOC-05 | Superior BPDU on SW-CORE Fa0/1, VLAN 10 | ROOTGUARDBLOCK (2), root-inconsistent state | Restore expected STP topology; confirm forwarding and inconsistent-port status |

## Analyst notes

The incident IDs above are report-local labels. Cisco severity 2 denotes critical and severity 4 denotes warning; these are log severities, not independently assessed incident risk. Correlate source device, interface, VLAN and lab timestamp. The log collector received events from SW-HR (192.168.99.3) and SW-CORE (192.168.99.2). Some messages are truncated by the simulation UI. Earlier recurring STP events on VLANs 1, 998 and 999 were corrected by setting the core's intended bridge priority. The subsequent audit showed zero inconsistent ports.

## Evidence

Original filenames in the supplied archive:

- `SOC-ACL-Packet-drop 18.png`
- `PS-06_Security_Violation_Detected 28.png`
- `PS-07_Port_Recovery 29.png`
- `DHCP-07_Rogue_DHCP_Offer_Blocked 48.png`
- `SOC-SYSLOG-03_Centralized_Port_Security_Alert 60.png`
- `SOC-SYSLOG-06_Centralized_BPDU_Guard_Alert 61.png`
- `SOC-SYSLOG-12_Centralized_Security_Incidents 62.png`
- `SOC-SYSLOG-13_Root_Guard_Recovery. 63.png`

See the [central event screenshot](../evidence/syslog-incidents.jpg) and [technical report](Enterprise_Network_Technical_Report.pdf).

## Limitations and next steps

The evidence supports controlled network incidents and centralized Syslog collection, not a production SOC or SIEM deployment. DAI blocking was not independently demonstrated. IP Source Guard was not available through the attempted command. Verify all switch SSH policies and perform a documented restore on a disposable lab copy. Keep credentials and unsanitized configuration files private.
