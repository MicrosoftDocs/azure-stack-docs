---
title: "Azure Operator Nexus Network Packet Broker – Network TAP Rules"
description: Conceptual overview of Network TAP Rules in Azure Operator Nexus Network Packet Broker.
author: rbhupatiraju-ms
ms.author: rbhupatiraju
ms.service: azure-operator-nexus
ms.topic: concept-article
ms.date: 08/16/2025
ms.custom: template-concept
---

# Network TAP rules in Network Packet Broker

The Network Packet Broker (NPB) allows operators to monitor service traffic flows by tapping into the network and sending packet copies to probe applications. These probe applications process the data and provide network-level visibility to aid in service planning and troubleshooting.

Network TAP rules define how traffic is matched, filtered, and forwarded to designated destinations. This article explains the concepts, supported configurations, and constraints of Network TAP rules.

## Network TAP resource

A Network TAP resource represents the configuration that controls destinations, neighbor groups, and TAP rules.

### Key capabilities

* Define **destinations**: isolation domains or direct connections.
* Configure **neighbor groups** that can be mapped to a TAP.
* Apply **TAP rules** with match conditions and actions.

### Constraints

| Constraint                                    | Details                                      |
| --------------------------------------------- | -------------------------------------------- |
| Destination type                              | Isolation domain or direct connection        |
| Max isolation domains per TAP                 | 1                                            |
| Max destinations per TAP                      | 8                                            |
| Supported encapsulation for isolation domains | GRE, VXLAN                                   |
| Direct connections                            | Supported with NNIID                         |
| Max neighbor groups per TAP                   | 8                                            |
| TAP rule per destination                      | Only 1                                       |
| Match condition input                         | Inline (up to 2 MB) or file                   |
| File polling interval                         | 30–120 seconds (applies to all destinations) |
| Destination name uniqueness                   | All `destinations[].name` values must be unique (case-insensitive) within a NetworkTap and across all NetworkTaps under the same NPB |

## Network TAP rules

A TAP rule is a set of **match configurations**. Each configuration contains one or more **match conditions** (logical AND) and a set of **actions**.

When traffic matches all conditions in a configuration, the corresponding actions are applied. If conditions don’t match, evaluation continues to the next configuration.

### Match configuration methods

* **Inline** – enter values through Azure CLI or ARM client.
* **File-based** – provide rule definitions through a file stored in Azure Storage. Two mechanisms are supported:

  * **Pull**: Service periodically fetches the file based on the polling interval.
  * **Push**: An event triggers updates when the file changes.

Use file-based configuration for easier updates, larger rule sets, and dynamic match conditions. If the update content exceeds 2 MB, you must use file-based configuration.


## Static match conditions

Static match conditions define fixed parameters for filtering traffic. Supported condition types are:

| Condition type     | Details                                 |
| ------------------ | --------------------------------------- |
| Encapsulation type | GTPv1 supported                         |
| VLAN match         | VLAN IDs 1–4094, single or range        |
| Inner VLAN match   | Supported only when VLAN is defined     |
| Protocol types     | IP protocols 1–255                      |
| Source IP          | IPv4/IPv6 prefixes or dynamic IP groups |
| Destination IP     | IPv4/IPv6 prefixes or dynamic IP groups |
| Source port        | Ports 1–65535 or port groups            |
| Destination port   | Ports 1–65535 or port groups            |

> [!NOTE]
> - All destination name values must be unique (case-insensitive) within a single NetworkTap and across all NetworkTaps associated with the same NPB. Duplicate names cause PUT, Enable, and Resync operations to fail. Duplicates that predate validation might exist that also block these operations until you disable the affected tap, rename its destination to a unique name by using a PATCH operation, and re-enable it. The error given in this case lists all affected taps in the fabric.
> - IPv4 prefixes in `ipPrefixValues` must be in canonical dotted-decimal form with **no leading zeros** (for example, `10.10.10.0/24`, not `010.10.10.0/24`). Non-canonical IPv4 literals are rejected with a 400 error.

### Example – VLAN and IP match (IPv4)

```json
{
  "matchConfigurationName": "NWTAPRule1_M1",
  "ipAddressType": "IPv4",
  "matchConditions": [
    {"vlanMatchCondition": {"vlans": ["100", "200-300"]}},
    {"ipCondition": {
        "type": "SourceIP",
        "prefixType": "Prefix",
        "ipPrefixValues": ["10.10.10.0/24", "10.10.11.0/24"]
    }}
  ],
  "actions": [{"type": "redirect", "destinationId": "neighbor-group-id"}]
}
```

## Dynamic match conditions

Dynamic match configurations allow frequently changing field sets (VLANs, IPs, or ports) to be grouped under reusable names.

For example, a VLAN group can be defined once and referenced across multiple match conditions.

```json
"vlanMatchCondition": {"vlanGroupNames": ["vlan-fieldset-1", "vlan-fieldset-2"]}
```

## Actions

Each match configuration can trigger one or more actions.

| Action       | Description                                             |
| ------------ | ------------------------------------------------------- |
| **Drop**     | Discard matched packets                                 |
| **Count**    | Increment packet counter (with or without counter name) |
| **Redirect** | Forward traffic to specified endpoints (load-balanced)  |
| **Mirror**   | Duplicate traffic to one or more endpoints              |
| **Goto**     | Jump to another match configuration                     |
| **Log**      | Not supported                                           |

> [!Note]
> If no action is specified, **Permit** is implicit.

## Examples

### Example 1 – GTPv1 encapsulation with IPv6

```json
{
  "matchConfigurationName": "TP_VPROBE_IPV6_GTPv1_ENCAPS_M2",
  "ipAddressType": "IPv6",
  "matchConditions": [
    {"vlanMatchCondition": {"vlans": ["1045","1047"]}},
    {"encapsulationType": "GTPv1",
     "ipCondition": {
       "type": "SourceIP",
       "prefixType": "Prefix",
       "ipPrefixValues": ["2F::/100", "3F::/100"]
     }}
  ],
  "actions": [{"type": "count"}, {"type": "redirect", "destinationId": "neighbor-group-id"}]
}
```

### Example 2 – Unsupported configuration (GTPv1 + port condition)

```json
{
  "matchConfigurationName": "TP_VPROBE_IPV4_GTPv1_ENCAPS_PORT_CONDITION",
  "ipAddressType": "IPv4",
  "matchConditions": [
    {"vlanMatchCondition": {"vlans": ["1045","1047"]}},
    {"encapsulationType": "GTPv1",
     "ipCondition": {
       "type": "SourceIP",
       "prefixType": "Prefix",
       "ipPrefixValues": ["10.10.10.0/24", "10.10.11.0/24"]
     },
     "portCondition": {
       "portType": "SourcePort",
       "layer4Protocol":"TCP",
       "ports": ["50", "301", "300-305"]
     }}
  ],
  "actions": [{"type": "drop"}]
}
```

> [!Note]
> GTPv1 with port conditions isn’t supported due to TCAM profile limitations. Attempting this configuration results in **GNMI Set failures**.


## Known limitations

* GTPv1 with port conditions isn’t supported.
* Only GRE/VXLAN encapsulation supported for isolation domains.
* Packet truncation on the `M8-A400-A100-C16-ab` and `-ac` NPB SKUs uses two reserved loopback ports (`Ethernet5/1` for `redirect`, `Ethernet17/1` for `mirror`). As a result, truncation is limited to one neighbor group and one NNI per NPB on a first-come, first-served basis. The system rejects additional TAPs that request truncation against a different neighbor group or NNI. Multiple TAP rules can share the allocated neighbor group or NNI. When their truncation sizes differ, the largest value applies to all of them. These loopback ports aren't redundant.

## Additional resources 
[Concepts: Network Packet Broker](./concepts-nexus-network-packet-broker.md)
[How to configure Network Packet Broker](./howto-configure-network-packet-broker.md)