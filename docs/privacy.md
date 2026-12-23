# Who can view a sighting?

[简体中文](privacy.zh-CN.md) · [Home](../README.md) · [Architecture](architecture.md)

**Architecture proposal** · A gateway can discover a passing tag while the app is closed. Wearers should know who can see sightings, how long sharing lasts and how to stop it. These safeguards are proposed.

## Who decides?

- **Children and guardians.** Guardians manage sharing and explain what the wristband records and who can see it in language the child understands. Listen to the child’s preferences and give them a clear way to seek help or raise concerns. Keep real names, schools and home addresses out of public identifiers.
- **Older adults and other adult wearers.** Wearers decide whether to enable discovery, whom to share with and for how long. They can review permissions, pause or withdraw sharing at any time. Family ties, caregiving responsibilities and purchasing the device confer no automatic access.
- **Pets and belongings.** Users can invite others to help and revoke that access. An item can reveal the movements of whoever carries it, so safeguards against unwanted tracking still apply.

## Who sees what?

Households can leave at any time. Their gateways should then stop forwarding and clear queued messages. Gateways should discard unrelated information locally. Contributing coverage gives a household no access to anyone else's sightings.

The provider shares only a time window, a broad area and a temporary identifier. If these could identify one household, widen the area or withhold the report. Check authorization on every lookup. Revocation should immediately end that viewer’s access.

## Retention and abuse prevention

Keep only the latest valid sighting per tag. Duplicate messages should never extend its lifetime. Expiry, disabling discovery or unpairing a tag should clear related records and caches. The default lifetime remains open for discussion.

Anyone, including a relative, could misuse a tag. People need alerts about unfamiliar tags traveling with them, ways to find and disable a tag and a reporting channel accessible without an account. Disputes should suspend forwarding and viewing. Preventing repeated lookups from revealing someone’s movements remains an open question.
