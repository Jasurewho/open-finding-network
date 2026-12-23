# From a broadcast to a sighting

[简体中文](architecture.zh-CN.md) · [Home](../README.md) · [Protocols and hardware reuse](evidence.md) · [Privacy](privacy.md)

**Architecture proposal** · A passing tag can update the latest sighting automatically. Opening the app reads the latest valid record without triggering a gateway scan.

## Wearing a tag and viewing a sighting

The wearer is the person carrying the tag. An authorized viewer can see its sightings in the app. One person can fill both roles. Family members or caregivers may assist within their permissions. See [Privacy and abuse prevention](privacy.md).

For example, an older adult might share wristband sightings with a relative for one outing. For a pet collar or luggage tag, the service still checks who can view the sighting.

## How a sighting travels

1. **Tag** · A wristband, pet collar or luggage tag periodically broadcasts a short message with a rotating identifier.
2. **Participating gateway** · The router receives compatible messages on its operating channel, notes the time and discards unrelated information. Several gateways may hear one broadcast.
3. **Coverage provider** · The operator maps the receiving gateway to a broad area and relays a sighting to the tag’s home service under a shared agreement.
4. **Home service** · The service verifies the source, merges duplicates and keeps the latest valid record by observation time. It checks current authorization each time someone views a sighting.

## The wristband in the park

| Time | Event | Sighting shown in the app |
| --- | --- | --- |
| 14:32 | A gateway near the garden hears the wristband | The observation falls in the 14:30 to 14:35 window |
| 14:40 | Dad opens the app. The service checks his access | Wristband last seen near the community garden |
| 14:43 | A delayed report from 14:20 arrives | The newer garden sighting stays visible |
| 14:50 | A newer sighting near the library is verified | The wristband’s area and time window update |

In this fictional example the app identifies the wristband as the source. When the record expires, it shows “No recent sightings” until a new observation arrives. A wristband sighting alone cannot establish the child’s current location.

## How two vendors cooperate

Operators agree on routing rotating identifiers, representing time and area, verifying sources and merging duplicates. The coverage provider needs no wearer or viewer identities. The home service needs no precise household address.
