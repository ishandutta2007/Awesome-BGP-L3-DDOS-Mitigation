# Awesome-BGP-L3-DDOS-Mitigation

## Top BGP & L3 DDoS Mitigation Ecosystem



<div align="center">

![Awesome BGP & L3 DDoS Mitigation](assets/banner.svg)

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
[![Awesome](https://awesome.re/badge.svg)](https://github.com/ishandutta2007/Awesome-Awesome-Awesome)
[![Contributions Welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg?style=flat)](CONTRIBUTING.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

</div>



---



# 🚀 Awesome BGP & L3 DDoS Mitigation



> 🌟 A curated directory of leading cloud Anycast scrubbing networks, carrier-grade L3/L4 DDoS protection providers, open-source eBPF/XDP line-rate packet filters, BGP Flowspec/RTBH controllers, and NetFlow/sFlow anomaly detection toolkits for **Autonomous System (ASN) Protection**, **Volumetric Flood Scrubbing**, and **Sub-Second Network Defense**.



---



## 📌 Overview



As volumetric terabit-scale floods, carpet-bombing attacks, and UDP reflection/amplification campaigns target entire IP prefixes (`/24` and larger), **BGP & Layer 3/4 DDoS Mitigation** operates at the network edge—rerouting or scrubbing malicious packets before they saturate upstream transit links or origin routers.



This repository tracks the end-to-end BGP & L3/L4 DDoS defense stack:

- ☁️ **SaaS / Hosted Platforms**: Global Anycast BGP scrubbing networks (**Cloudflare Magic Transit**, **Akamai Prolexic**, **AWS Shield Advanced**, **Imperva DDoS**, **Radware DefensePro/Cloud**, **Netscout Arbor**, **Lumen DDoS**, **Nexusguard**, **Link11**, **Corero**).

- 🛠️ **Open-Source GitHub Projects**: Automated DDoS detection & BGP/Flowspec orchestration engines (**FastNetMon**, **Wanguard/open-source tools**, **ExaBGP**, **GoBGP**, **BIRD**, **FRRouting**), kernel-bypass eBPF/XDP & DPDK packet scrubbers (**Cilium XDP**, **Katran**, **XDP-Filter**, **xdp-cpumap-tc**, **Suricata**, **Snort**), and flow telemetry collectors (**pmacct**, **Akvorado**, **ElastiFlow**, **ntopng**).

- 📑 **Routing & Mitigation Protocols**: Open network standards (`BGP-4 Anycast`, `BGP Flowspec RFC 8955`, `RTBH Remote Triggered Black Hole`, `GRE / IPIP / CNI Tunnels`, `NetFlow v9 / IPFIX / sFlow`, `eBPF / XDP`) enabling automated prefix diversion and wire-speed packet dropping.



---



## 📑 Table of Contents



- [💡 What is BGP & L3 DDoS Mitigation?](#-what-is-bgp--l3-ddos-mitigation)

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)

- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)

- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)

  - [Top Open-Source Repositories (Ranked by Stars)](#-top-open-source-repositories-ranked-by-stars)

- [📈 Star History](#-star-history)

- [💖 Support](#-support)

- [🤝 How to Contribute](#-how-to-contribute)

- [⚖️ Disclaimer](#️-disclaimer)



---



## 💡 What is BGP & L3 DDoS Mitigation?



| Mechanism / Layer | Routing / Packet Architecture | Primary Focus |

|:---|:---|:---|

| **BGP Anycast Scrubbing + GRE** | BGP Prefix Announcement + Tunnel Return | 🌐 Announcing customer IP prefixes (`/24` IPv4 / `/48` IPv6) from global scrubbing centers, filtering attack traffic, and forwarding clean packets via GRE/IPsec/CNI. |

| **BGP Flowspec & RTBH** | `RFC 8955` Flow Rules & Blackhole Communities | 🚦 Pushing granular L3/L4 ACL rules (source/dest IP, protocol, ports, packet length) or blackhole routes directly to upstream transit providers in milliseconds. |

| **eBPF / XDP & DPDK Edge Filtering** | Kernel-Bypass Wire-Speed Packet Drop | ⚡ Inspecting and dropping tens of millions of packets per second (`Mpps`) inside the NIC driver (`XDP_DROP`) before Linux `sk_buff` allocation. |



---



## 📊 Sector Overview & Market Dynamics



> The global DDoS protection and mitigation market exceeds **$4.5 billion** and continues to expand rapidly as multi-terabit IoT botnets and automated carpet-bombing attacks challenge traditional perimeter firewalls. The sector is **moderately concentrated (oligopolistic) at the Tier-1 Anycast scrubbing layer**—where a handful of hyperscale and carrier networks (**Cloudflare Magic Transit**, **Akamai Prolexic**, **AWS Shield Advanced**, **Lumen**) dominate global volumetric capacity—while remaining **moderately fragmented across hybrid appliances, BGP Flowspec controllers, and open-source eBPF/XDP pipelines** (**FastNetMon**, **ExaBGP**, **GoBGP**, **Cilium XDP**).



---



## ☁️ SaaS / Hosted Platforms



Below is a detailed comparison of commercial cloud scrubbing networks, carrier DDoS mitigation services, and hybrid L3/L4 protection platforms. Companies are **sorted by size (market cap/valuation/revenue, descending)**:



| Product | Company Size (Market Cap / Valuation / Revenue) | Focus & Core Features | Mitigation Architecture & Capacity | Pricing & Starting Tiers | Free Tier & Free Trial Limits |

|:---|:---|:---|:---|:---|:---|

| **[AWS Shield Advanced](https://amazon.com)** | **~$2.3T+ Market Cap** (NASDAQ: AMZN; $100B+ AWS annual revenue run rate) | ☁️ Managed L3/L4/L7 DDoS protection for AWS resources (EC2, ELB, CloudFront, Route 53, Global Accelerator) with 24/7 **AWS Shield Response Team (SRT)** and cost protection. | AWS global edge network; automatic inline SYN/UDP/reflection mitigation | **$3,000/month** flat organization fee + outbound data transfer usage fees (1-year commitment) | **AWS Shield Standard is Free** (automatic always-on L3/L4 protection for all AWS customers; no 24/7 SRT or cost protection) |

| **[Cloudflare Magic Transit](https://cloudflare.com)** | **~$35B+ Market Cap** (NYSE: NET; $1.6B+ annual revenue) | 🟠 Anycast BGP DDoS mitigation protecting entire corporate/ISP IP subnets (`BYOIP` or Cloudflare-leased IPs) with sub-3-second mitigation and GRE/IPsec/CNI return. | **300+ Tbps** Anycast network across 330+ cities; autonomous **dosd** edge rules | **Starts ~$3,000–$5,000+/month** (based on clean bandwidth & `/24` prefixes) | **Free-forever Cloudflare Free plan** for basic DNS/HTTP DDoS; **14–30 day enterprise POC trial** for Magic Transit BGP/GRE |

| **[Imperva DDoS Protection (Thales)](https://imperva.com)** | **~$35B+ Parent Market Cap** (EPA: HO; €20B+ Thales Group revenue) | 🛡️ Always-on and on-demand BGP/GRE DDoS protection for networks, individual IPs, and DNS infrastructure backed by a 3-second mitigation SLA. | **15+ Tbps** global scrubbing network with automated BGP diversion & Flowspec | **Starts ~$2,500–$4,000+/month** (based on clean traffic throughput) | **14-day guided proof-of-concept trial** (up to 10 Gbps clean traffic evaluation upon sales consultation) |

| **[Akamai Prolexic](https://akamai.com)** | **~$14B+ Market Cap** (NASDAQ: AKAM; $3.9B+ annual revenue) | 🔵 Carrier-grade cloud DDoS scrubbing platform protecting data centers and hybrid clouds via BGP routed/GRE tunnels, **Prolexic Network Cloud**, and 24/7 SOCC. | **20+ Tbps** dedicated scrubbing capacity across 30+ global scrubbing centers | **Starts ~$5,000–$15,000+/month** (scaled by clean bandwidth & `/24` prefixes) | **14–30 day enterprise POC trial** (tailored BGP/GRE architecture assessment & SOCC demo) |

| **[Lumen DDoS Mitigation](https://lumen.com)** | **~$5B+ Market Cap** (NYSE: LUMN; $13B+ annual revenue) | 📡 Tier-1 global backbone DDoS scrubbing leveraging Lumen's massive AS3356 transit network to drop volumetric floods directly on core carrier routers. | **200+ Tbps** global Tier-1 backbone capacity; native BGP Flowspec & scrubbing | **Starts ~$2,500–$5,000+/month** (standalone BGP scrubbing or bundled with Lumen IP Transit) | **30-day transit DDoS evaluation** (network vulnerability assessment & Flowspec trial for qualified ASN customers) |

| **[Netscout Arbor (Sightline & TMS / Cloud)](https://netscout.com)** | **~$1.5B+ Market Cap** (NASDAQ: NTCT; $830M+ annual revenue) | 🌐 The gold standard for ISPs, telcos, and enterprises combining **Arbor Sightline** telemetry/BGP Flowspec, **Threat Mitigation System (TMS)**, and **Arbor Cloud**. | Hybrid on-premise appliances + **15+ Tbps** Arbor Cloud scrubbing network | **Starts ~$3,000–$5,000+/month** (cloud clean-bandwidth tiers; ~$50,000+ appliance + annual subscription) | **14–30 day carrier/enterprise evaluation** (virtual Sightline/TMS lab & Arbor Cloud POC upon inquiry) |

| **[Radware (DefensePro & Cloud DDoS)](https://radware.com)** | **~$950M+ Market Cap** (NASDAQ: RDWR; $275M+ annual revenue) | ⚙️ Behavioral, zero-day L3–L7 DDoS mitigation combining **DefensePro** inline hardware/virtual appliances with **Cloud DDoS Protection** via BGP diversion. | Hybrid inline appliances (up to 400+ Gbps/unit) + **15+ Tbps** global cloud scrubbing | **Starts ~$2,000–$4,000+/month** (cloud tiers; appliance licensing separate) | **14-day interactive trial** & emergency under-attack onboarding (up to 72-hour rapid BGP diversion) |

---

## 🛠️ Open-Source GitHub Projects

### 🏆 Top Open-Source Repositories (Ranked by Stars)

| Repository | GitHub_Stars | Category & Core Capabilities |
|:---|:---|:---|
| **[cilium/cilium](https://github.com/cilium/cilium)** | [![GitHub_Stars](https://img.shields.io/github/stars/cilium/cilium?style=social&color=white)](https://github.com/cilium/cilium/stargazers) | ⚡ **eBPF / XDP Cloud-Native Networking & Security:** Provides line-rate XDP DDoS mitigation, BGP control plane, and L3/L4/L7 network policy enforcement. |
| **[ntop/ntopng](https://github.com/ntop/ntopng)** | [![GitHub_Stars](https://img.shields.io/github/stars/ntop/ntopng?style=social&color=white)](https://github.com/ntop/ntopng/stargazers) | 📊 **High-Speed Traffic & Anomaly Analysis:** Real-time NetFlow/sFlow/IPFIX collector with volumetric flood detection and behavioral alerting. |
| **[OISF/suricata](https://github.com/OISF/suricata)** | [![GitHub_Stars](https://img.shields.io/github/stars/OISF/suricata?style=social&color=white)](https://github.com/OISF/suricata/stargazers) | 🛡️ **Multi-Threaded IDS/IPS & Packet Inspection:** High-performance network threat detection engine with AF_PACKET/DPDK/XDP bypass support. |
| **[facebookincubator/katran](https://github.com/facebookincubator/katran)** | [![GitHub_Stars](https://img.shields.io/github/stars/facebookincubator/katran?style=social&color=white)](https://github.com/facebookincubator/katran/stargazers) | 🚀 **XDP-Based L4 Load Balancer:** Meta's C++/eBPF L4 load balancer and packet forwarder capable of handling massive packet-per-second (Mpps) floods. |
| **[FRRouting/frr](https://github.com/FRRouting/frr)** | [![GitHub_Stars](https://img.shields.io/github/stars/FRRouting/frr?style=social&color=white)](https://github.com/FRRouting/frr/stargazers) | 🌐 **Internet Routing Protocol Suite:** Full-featured BGP-4, BGP Flowspec (`RFC 8955`), and RTBH routing daemon for Linux edge routers. |
| **[osrg/gobgp](https://github.com/osrg/gobgp)** | [![GitHub_Stars](https://img.shields.io/github/stars/osrg/gobgp?style=social&color=white)](https://github.com/osrg/gobgp/stargazers) | 🔧 **Go-Based BGP Implementation:** Programmable BGP daemon with gRPC API, native BGP Flowspec, and RPKI support for automated DDoS mitigation. |
| **[pavel-odintsov/fastnetmon](https://github.com/pavel-odintsov/fastnetmon)** | [![GitHub_Stars](https://img.shields.io/github/stars/pavel-odintsov/fastnetmon?style=social&color=white)](https://github.com/pavel-odintsov/fastnetmon/stargazers) | 🚨 **High-Performance DDoS Detector:** Sub-second NetFlow/sFlow/IPFIX/mirroring analyzer with automated BGP RTBH and Flowspec announcement triggers. |
| **[snort3/snort3](https://github.com/snort3/snort3)** | [![GitHub_Stars](https://img.shields.io/github/stars/snort3/snort3?style=social&color=white)](https://github.com/snort3/snort3/stargazers) | 🔍 **Next-Gen Intrusion Prevention System:** Modular L3/L4/L7 packet inspection and rate-limiting engine for edge and inline DDoS defense. |
| **[akvorado/akvorado](https://github.com/akvorado/akvorado)** | [![GitHub_Stars](https://img.shields.io/github/stars/akvorado/akvorado?style=social&color=white)](https://github.com/akvorado/akvorado/stargazers) | 📈 **Flow Collector & Enricher:** Modern NetFlow/IPFIX/sFlow collector with BGP/GeoIP enrichment for ASN-level traffic visibility. |
| **[Exa-Networks/exabgp](https://github.com/Exa-Networks/exabgp)** | [![GitHub_Stars](https://img.shields.io/github/stars/Exa-Networks/exabgp?style=social&color=white)](https://github.com/Exa-Networks/exabgp/stargazers) | 🚦 **The BGP Swiss Army Knife:** Python-based BGP route injector widely used to automate RTBH and BGP Flowspec rules from DDoS detectors. |
| **[pmacct/pmacct](https://github.com/pmacct/pmacct)** | [![GitHub_Stars](https://img.shields.io/github/stars/pmacct/pmacct?style=social&color=white)](https://github.com/pmacct/pmacct/stargazers) | 📡 **Passive Network Telemetry Suite:** Multi-purpose NetFlow/sFlow/IPFIX/BGP/BMP collector for ISP-scale traffic accounting and anomaly detection. |
| **[xdp-project/xdp-tools](https://github.com/xdp-project/xdp-tools)** | [![GitHub_Stars](https://img.shields.io/github/stars/xdp-project/xdp-tools?style=social&color=white)](https://github.com/xdp-project/xdp-tools/stargazers) | ⚡ **XDP Utilities & Packet Filtering:** Official `xdp-filter`, `xdp-dump`, and `libxdp` toolkit for wire-speed L3/L4 packet dropping in the Linux kernel. |
| **[CZ-NIC/bird](https://github.com/CZ-NIC/bird)** | [![GitHub_Stars](https://img.shields.io/github/stars/CZ-NIC/bird?style=social&color=white)](https://github.com/CZ-NIC/bird/stargazers) | 🐦 **BIRD Internet Routing Daemon:** Lightweight, high-speed BGP routing daemon powering IXP route servers, Anycast nodes, and Flowspec/RTBH edge routers. |

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-BGP-L3-DDOS-Mitigation&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-BGP-L3-DDOS-Mitigation&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome BGP & L3 DDoS Mitigation**! 🙏 If you find this curated list helpful for securing your Autonomous System (ASN), building eBPF/XDP filters, or evaluating Anycast scrubbing providers:

- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize your own network defense stack
- 📢 **Share** it with fellow network engineers and SecOps teams
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)** to support ongoing maintenance and research!

---

## 🤝 How to Contribute

Contributions are welcome! Please feel free to submit a Pull Request or open an Issue to add new BGP Flowspec tools, eBPF/XDP filters, carrier scrubbing networks, or updated pricing/benchmarks.

---

## ⚖️ Disclaimer

Pricing, market capitalization, and capacity figures are approximate public estimates intended for comparison and research purposes. Always verify current SLAs, clean-bandwidth tiers, and trial terms directly with each vendor.
