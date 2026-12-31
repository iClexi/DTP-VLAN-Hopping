**English** &nbsp; / &nbsp; [Español](README.es.md)

<h1 align="center">Access ports and VLAN boundaries</h1>

Compare the planned role of each switch port with its operational mode. Separate endpoint ports from approved inter-switch trunks and review their allowed VLANs.

I reviewed the screenshots included in this lab. The observations refer to the original material. The December 27, 2026 review involved no live network traffic.

## 1. Compare the intended role with the configuration

On `Gi0/1` I identified `switchport mode access`, VLAN 10 and `switchport nonegotiate`. The PortFast message calls out the trunking case. An operational mode check and an authorized traffic test are still needed to complete the record.

![Compare the intended role with the configuration](images/dtp_05_mitigacion_puerto_acceso.png)

## Verification record

Keep a private copy of the worksheet for new measurements. Use the same device, VLAN and time window. Include the source and date of each observation and leave unverified fields blank.

| Observation | Baseline | After control | Evidence, source and date |
| --- | --- | --- |
| Expected role | | | |
| Operational mode | | | |
| Assigned VLAN | | | |
| Approved traffic | | | |

An endpoint with voice and data service may have two documented VLANs. Check the intended service before treating that as a mismatch.

[Download the CSV worksheet](docs/observations.csv) · [Cisco](https://www.cisco.com/c/en/us/td/docs/switches/lan/c9000/lyr2-fwd/vlan/vlan-configuration-guide/configure-vlan-trunks.pdf#page=19)

---

[MIT](LICENSE) for original contributions by Michael Robles. Third-party code, brands and assets retain their own terms.
