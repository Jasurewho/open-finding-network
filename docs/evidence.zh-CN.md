# 现有 Wi-Fi 协议与硬件复用

[English](evidence.md) · [项目首页](../README.zh-CN.md) · [跨网架构](architecture.zh-CN.md)

**架构提案**　IEEE 802.11bc 已经定义了未入网设备通过接入点转交短消息的机制。对具备相应无线能力的设备，可以沿用现有硬件，通过软件实现中继。

## 标签可以直接广播

[IEEE 802.11bc-2023](https://standards.ieee.org/ieee/802.11bc/7450/) 引入了增强广播服务（EBCS）。[IEEE 工作组说明](https://www.ieee802.org/11/Reports/tgbc_update.htm)将这项扩展定位在介质访问控制层（MAC），覆盖发送端和接收端之间尚未建立关联的情形。

其中的上行中继适合低功耗标签。标签可以直接发出短消息，无需事先逐个寻找或连接附近的接入点。工作在相应信道上的多个参与接入点都可能收到同一条消息，再依据各自的服务约定转交。

[无线宽带联盟大会技术介绍第 62 至 63 页](https://www.wirelessglobalcongress.com/wp-content/uploads/2023/07/WBA_WGC-AMERICAS-2023-Day-TWO-v3FINAL.pdf#page=62)以机场行李为例，展示了追踪器经过不同接入点、由接收方附加当地位置信息的场景。消息按尽力交付方式传递。应用显示标签被发现的时间，方便查看者判断线索的新旧。

## 现有硬件可以怎样复用

无线芯片已经具备相应收发能力时，网关软件可以承担消息识别与转交。网络侧的代理服务可以处理消息核验、转发策略和频率控制。多个接入点也可以共用一个代理。[Real Wireless 的架构说明和图 2](https://assets.publishing.service.gov.uk/media/6837151cf5df370a4eaa2ca7/RW_spectrum_sandbox-D1.7_PoC_data_sharing_solution_v2.0_20250211.pdf#page=8)展示了这种分工。

英国频谱沙盒项目的[技术报告第 2.2.2 节](https://assets.publishing.service.gov.uk/media/6837152d9411f0341f3236f7/RW_spectrum_sandbox_D1.9_Insights_report_v2.12_08042025.pdf#page=9)指出，在其研究的 6 GHz 场景中，可以通过软件启用 Wi-Fi 6E 现有硬件上的相关能力。[第 2.4.2 节](https://assets.publishing.service.gov.uk/media/6837152d9411f0341f3236f7/RW_spectrum_sandbox_D1.9_Insights_report_v2.12_08042025.pdf#page=13)也区分了所需的软件或固件支持。这个案例说明了复用硬件的可行性。不同家用设备支持哪些功能，取决于各自的实现。

## 开放寻找网络负责哪一段

终端与接入点之间可以沿用 EBCS 的上行中继机制。接下来需要由各网络约定如何把线索交给正确的服务，如何表达时间和粗略区域，以及如何保护住户和标签使用者。

[Packet Broker](https://www.thethingsindustries.com/docs/concepts/packet-broker/) 允许不同的 LoRaWAN 网络约定转交哪些消息和位置信息。我们借鉴这种协作方式，让提供 Wi-Fi 覆盖的网络与管理标签的服务能够独立运营。
