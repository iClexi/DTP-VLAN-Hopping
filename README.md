**English** &nbsp; / &nbsp; [Español](README.es.md)

# DTP and VLAN hopping · Access ports and trunks

The initial SW1 query returned directly to the prompt. In the second reading, `Gi0/1` appeared as `trunking`. This lab shows how to read that change and how each type of link was configured.

> This lab ran on an isolated virtual network. Screenshots and results come from the original session. Identifying details have been omitted from the affected examples.

## 1. Lab topology

```text
         R-1 (Fa0/0)
              |
            Gi0/0
             SW1
            /   \
    Gi0/1  /     \  Gi0/2
       VLAN 10   VLAN 20
```

| Device | Role | Interface | Network or VLAN |
| --- | --- | --- | --- |
| R-1 | Gateway | Fa0/0 | Lab network, /24 |
| SW1 | Switch | Gi0/0, Gi0/1, Gi0/2 | VLAN 10 and VLAN 20 |
| Kali Linux VMware | Test workstation | eth0 toward Gi0/1 | VLAN 10 |
| Kali-1 | Second lab host | SW1 Gi0/2 | VLAN 20 |

The design reserves Gi0/0 for the trusted trunk and assigns Gi0/1 to a workstation. The port shown in the query therefore matters as much as the VLAN list.

## 2. Initial SW1 state

The switch was queried for its active trunks.

```cisco
show interfaces trunk
```

![The initial SW1 query returns to the prompt without listing ports](images/dtp_02_trunk_antes_ataque.png)

The first screenshot shows no interfaces in the list. Determining an access port's administrative mode and assigned VLAN also requires its port configuration.

## 3. Checking the state change

The second screenshot records another `show interfaces trunk` reading on SW1.

![Gi0/1 in trunking state with 802.1Q encapsulation and VLANs 10 and 20 allowed](images/dtp_04_trunk_despues_ataque.png)

| Console field | Observed value | Interpretation |
| --- | --- | --- |
| `Port` | `Gi0/1` | Interface assigned to the user device in the design. |
| `Mode` | `auto` | Administrative mode reported by the device. |
| `Encapsulation` | `802.1q` | Link encapsulation in this reading. |
| `Status` | `trunking` | Operational port state. |
| `Native vlan` | `10` | Native VLAN on Gi0/1 before the correction. |

### Allowed, active and forwarding VLANs

The output contains three distinct lists. Read them in order before drawing conclusions about traffic.

| Section | Result for Gi0/1 |
| --- | --- |
| `Vlans allowed on trunk` | `10,20` |
| `Vlans allowed and active in management domain` | `10,20` |
| `Vlans in spanning tree forwarding state and not pruned` | `none` |

The last row reads `none`. The capture establishes trunk negotiation but does not demonstrate that the two hosts exchanged cross-VLAN traffic.

## 4. Apply the user-port countermeasure

User ports should not negotiate trunks. The countermeasure sets access mode, assigns a specific VLAN and disables DTP with `switchport nonegotiate`.

```cisco
configure terminal
interface gi0/1
 description PUERTO-USUARIO-MITIGADO
 switchport mode access
 switchport access vlan 10
 switchport nonegotiate
 spanning-tree portfast
 no shutdown
end
write memory
```

![Gi0/1 in access mode with VLAN 10, negotiation disabled and a PortFast warning](images/dtp_05_mitigacion_puerto_acceso.png)

On `Gi0/1` I identified `switchport mode access`, VLAN 10 and `switchport nonegotiate`. The PortFast message calls out the trunking case. An operational mode check and an authorized traffic test are still needed to complete the record.

The console warning explains that PortFast belongs on a link to an end host. In this diagram that link is Gi0/1. The next block refers to a different port.

## 5. Configure trusted trunks explicitly

Links intended to operate as trunks are configured manually with DTP disabled.

This block comes from the lab notes. The screenshot shows the Gi0/0 trunk settings and ends before the last lines of the transcript.

```cisco
configure terminal
interface gi0/0
 description TRUNK-CONFIABLE
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20
 switchport nonegotiate
 no shutdown
end
write memory
```

![SW1 sets Gi0/0 as a static trunk and limits the list to VLANs 10 and 20](images/dtp_06_trunk_confiable.png)

Both configurations use `switchport nonegotiate`. On Gi0/1 it is paired with access mode. On Gi0/0 it is paired with trunk mode and an explicit VLAN list.

## 6. Use a native VLAN without users

To reduce the risk of VLAN hopping, the recommendation is to use a native VLAN that no end users are assigned to.

```cisco
configure terminal
vlan 999
 name NATIVE_UNUSED
interface gi0/0
 switchport trunk native vlan 999
end
write memory
```

![Creating NATIVE_UNUSED and setting native VLAN 999 on Gi0/0](images/dtp_07_vlan_nativa_no_usada.png)

VLAN 999 in this step belongs to Gi0/0. The earlier native VLAN 10 reading belonged to Gi0/1. These are two different interfaces.

## 7. Result and final checks

| Interface | Intended use | Recorded configuration | Remaining check |
| --- | --- | --- | --- |
| Gi0/1 | End host | Access, VLAN 10, no negotiation | Confirm the post-change operational mode. |
| Gi0/0 | Authorized trunk | 802.1Q, VLANs 10 and 20, native VLAN 999 | Check the peer and forwarding state. |
| Gi0/2 | Second client | VLAN 20 in the diagram | Check the port and permitted connectivity. |

A later reading of the same query lets you compare the trunk list with the intended topology. The worksheet records authorized traffic testing separately.

## Verification record

Keep a private copy of the worksheet for new measurements. Use the same device, VLAN and time window. Include the source and date of each observation and leave unverified fields blank.

| Observation | Baseline | After control | Evidence, source and date |
| --- | --- | --- | --- |
| Expected role | | | |
| Operational mode | | | |
| Assigned VLAN | | | |
| Approved traffic | | | |

An endpoint with voice and data service may have two documented VLANs. Check the intended service before treating that as a mismatch.

[Download the CSV worksheet](docs/observations.csv) · [Cisco](https://www.cisco.com/c/en/us/td/docs/switches/lan/c9000/lyr2-fwd/vlan/vlan-configuration-guide/configure-vlan-trunks.pdf#page=19)

---

[MIT license](LICENSE)
