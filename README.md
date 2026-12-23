# Open Finding Network

> **Every Wi-Fi signal could help bring someone home.**  
> 让每一束 Wi-Fi 信号，都有机会帮助一次重逢。

[简体中文](README.zh-CN.md) · [Architecture](docs/architecture.md) · [Protocols and hardware reuse](docs/evidence.md) · [Privacy and abuse prevention](docs/privacy.md)

**Architecture proposal · Feedback welcome**  
Volunteer Wi-Fi gateways could help families find each other when separated, and help people find missing pets and lost belongings.

## A clue when people get separated

A child and their dad lose sight of each other in a crowded park. Dad opens the app and sees **“Child’s wristband · 14:30 to 14:35 · Near the community garden.”** A participating router heard the wristband a few minutes earlier, while the app was closed.

Before visiting a flower market with her daughter, a grandmother shares sightings of her wristband with her daughter and selects “Today only.” If they get separated, her daughter can check the latest sighting. The grandmother can stop sharing at any time.

**Discovery happens as a tag passes. Authorized people can check later without reporting a loss first.**

![A gateway hears the tag at 14:32. The service updates the latest sighting. An authorized family member opens the app at 14:40.](assets/overview.png)

## How can home Wi-Fi help?

Tags broadcast short messages without joining household networks. Participating gateways relay compatible messages heard on their operating channel. The app shows roughly where and when a receiver last heard the tag. A wristband may have been removed, or the wearer may have moved on.

## What we want to build together

- **Shared coverage** · Households choose whether to contribute and can leave at any time.
- **Interoperability** · Inspired by [The Things Network](https://www.thethingsnetwork.org/community), gateway providers and tag services agree on how to relay sightings across networks.
- **Personal choice** · Wearers should know who can view sightings. Children need age-appropriate explanations and guardian support. Adults decide whether to share.

Please use fictional scenarios in Issues and keep personal details, locations and device records private. This is a proposal. Sightings cannot guarantee a live location or replace emergency services.

## License

The original text and diagrams in this repository are available under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may share and adapt them, including for commercial use. Please credit [Open Finding Network by Jasurewho](https://github.com/Jasurewho/open-finding-network), link to the license and indicate any changes. Third-party material remains subject to its own terms. [Full license](LICENSE)
