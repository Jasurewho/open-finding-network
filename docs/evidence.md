# Wi-Fi standards and hardware reuse

[简体中文](evidence.zh-CN.md) · [Home](../README.md) · [Architecture](architecture.md)

**Architecture proposal** · IEEE 802.11bc defines how an unassociated device can relay a short message through an access point. On compatible equipment, software can provide the relay function using existing radio hardware.

## A tag can broadcast directly

[IEEE 802.11bc-2023](https://standards.ieee.org/ieee/802.11bc/7450/) introduced Enhanced Broadcast Services (EBCS). The [IEEE working group](https://www.ieee802.org/11/Reports/tgbc_update.htm) describes a change to the medium access control (MAC) layer that also covers transmitters and receivers with no prior association.

Uplink relaying suits low-power tags. A tag can send a short message without first discovering or joining nearby access points. Several participating receivers on the right channel may hear the same transmission and forward it under their respective service agreements.

[Slides 62 and 63 of a Wireless Broadband Alliance conference presentation](https://www.wirelessglobalcongress.com/wp-content/uploads/2023/07/WBA_WGC-AMERICAS-2023-Day-TWO-v3FINAL.pdf#page=62) illustrate a luggage tracker passing different airport access points. Receivers can add local position information before forwarding the message. Delivery is best effort. Showing the observation time helps viewers judge how recent a sighting is.

## Reusing the radio already in a gateway

If the radio supports the relevant transmissions, gateway software can recognize and relay messages. A network proxy can validate messages, apply forwarding policies and limit reporting rates. Several access points can share a proxy, as shown in [Real Wireless's architecture discussion and Figure 2](https://assets.publishing.service.gov.uk/media/6837151cf5df370a4eaa2ca7/RW_spectrum_sandbox-D1.7_PoC_data_sharing_solution_v2.0_20250211.pdf#page=8).

The UK spectrum sandbox [technical report, section 2.2.2](https://assets.publishing.service.gov.uk/media/6837152d9411f0341f3236f7/RW_spectrum_sandbox_D1.9_Insights_report_v2.12_08042025.pdf#page=9), describes enabling the feature in software on existing Wi-Fi 6E hardware for its 6 GHz use case. [Section 2.4.2](https://assets.publishing.service.gov.uk/media/6837152d9411f0341f3236f7/RW_spectrum_sandbox_D1.9_Insights_report_v2.12_08042025.pdf#page=13) discusses the software or firmware support involved. This example illustrates the feasibility of hardware reuse. Support in a specific home gateway depends on its implementation.

## Where Open Finding Network fits

EBCS can carry the uplink from a tag through a participating access point. Operators still need to agree on how to route a sighting to the right service, represent a time window and coarse area, and protect households and tag users.

[Packet Broker](https://www.thethingsindustries.com/docs/concepts/packet-broker/) lets LoRaWAN operators decide what messages and location information to exchange. We draw on that model to let Wi-Fi coverage providers and tag services operate independently.
