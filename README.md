# Awesome-BGP-L3-DDOS-Mitigation

# Top BGP & L3 DDoS Mitigation Ecosystem

<div align="center">

<a href="https://github.com"><img src="https://shields.io" alt="Awesome"/></a><a href="https://discord.gg"><img src="https://shields.io" alt="Discord" /></a>
[![Awesome](https://awesome.re)](https://github.com)
[![GitHub_Stars](https://shields.io)](https://github.com)
[![GitHub forks](https://shields.io)](https://github.com)
[![Contributions Welcome](https://shields.io)](CONTRIBUTING.md)
[![License: MIT](https://shields.io)](LICENSE)
<a href="https://github.com"><img alt="GitHub followers" src="https://shields.io" /></a>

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

> The global DDoS protection and mitigation market exceeds **$4.5 billion** and continues to expand rapidly as multi-terabit IoT botnets and automated carpet-bombing attacks challenge traditional perimeter firewalls. Enterprises and hosting providers combine **cloud Anycast scrubbing networks** (**Cloudflare Magic Transit**, **Akamai Prolexic**, **AWS Shield Advanced**, **Lumen**) and **hybrid on-premise/cloud appliances** (**Netscout Arbor**, **Radware**, **Corero**) with **self-hosted BGP Flowspec & eBPF/XDP pipelines** (**FastNetMon**, **ExaBGP**, **GoBGP**, **XDP**) for sub-second automated mitigation.

---

## ☁️ SaaS / Hosted Platforms

Below is a detailed comparison of commercial cloud scrubbing networks, carrier DDoS mitigation services, and hybrid L3/L4 protection platforms. Companies are **sorted by size (market cap/valuation/revenue, descending)**:

| Product | Company Size (Market Cap / Valuation / Revenue) | Focus & Core Features | Mitigation Architecture & Capacity | Pricing & Starting Tiers | Free Tier & Free Trial Limits |
|:---|:---|:---|:---|:---|:---|
| **[AWS Shield Advanced](https://amazon.com)** | **~$2.3T+ Market Cap** (NASDAQ: AMZN; $100B+ AWS annual revenue run rate) | ☁️ Managed L3/L4/L7 DDoS protection for AWS resources (EC2, ELB, CloudFront, Route 53, Global Accelerator) with 24/7 **AWS Shield Response Team (SRT)** and cost protection. | AWS global edge network; automatic inline SYN/UDP/reflection mitigation | **$3,000/month** flat organization fee + outbound data transfer usage fees (1-year commitment) | **AWS Shield Standard is Free** (automatic basic L3/L4 protection for all AWS customers) |
| **[Cloudflare Magic Transit](https://cloudflare.com)** | **~$35B+ Market Cap** (NYSE: NET; $1.6B+ annual revenue) | 🟠 Anycast BGP DDoS mitigation protecting entire corporate/ISP IP subnets (`BYOIP` or Cloudflare-leased IPs) with sub-3-second mitigation and GRE/IPsec/CNI return. | **300+ Tbps** Anycast network across 330+ cities; autonomous **dosd** edge rules | **Custom enterprise pricing** (Typically **~$3,000–$5,000+/month** based on clean bandwidth & `/24` prefixes) | **No permanent free tier** for Magic Transit; free basic DNS/CDN DDoS on Cloudflare Free plan |
| **[Akamai Prolexic](https://akamai.com)** | **~$14B+ Market Cap** (NASDAQ: AKAM; $3.9B+ annual revenue) | 🔵 Carrier-grade cloud DDoS scrubbing platform protecting data centers and hybrid clouds via BGP routed/GRE tunnels, **Prolexic Network Cloud**, and 24/7 SOCC. | **20+ Tbps** dedicated scrubbing capacity across 30+ global scrubbing centers | **Custom enterprise pricing** (Typically **~$5,000–$15,000+/month** scaled by clean bandwidth & prefixes) | **No permanent free tier**; tailored enterprise architecture assessment & SOC demo |
| **[Imperva DDoS Protection (Thales)](https://imperva.com)** | **~$35B+ Parent Market Cap** (EPA: HO; €20B+ Thales Group revenue) | 🛡️ Always-on and on-demand BGP/GRE DDoS protection for networks, individual IPs, and DNS infrastructure backed by a 3-second mitigation SLA. | **15+ Tbps** global scrubbing network with automated BGP diversion & Flowspec | **Custom enterprise pricing** (Starts **~$2,500–$4,000+/month** based on clean traffic throughput) | **No permanent free tier**; guided proof-of-concept demo upon sales consultation |
| **[Netscout Arbor (Sightline & TMS / Cloud)](https://netscout.com)** | **~$1.5B+ Market Cap** (NASDAQ: NTCT; $830M+ annual revenue) | 🌐 The gold standard for ISPs, telcos, and enterprises combining **Arbor Sightline** telemetry/BGP Flowspec, **Threat Mitigation System (TMS)**, and **Arbor Cloud**. | Hybrid on-premise appliances + **15+ Tbps** Arbor Cloud scrubbing network | **Custom enterprise / carrier pricing** (Appliance + annual subscription or cloud clean-bandwidth tiers) | **No permanent free tier**; custom carrier/enterprise evaluation upon inquiry |
| **[Lumen DDoS Mitigation](https://lumen.com)** | **~$5B+ Market Cap** (NYSE: LUMN; $13B+ annual revenue) | 📡 Tier-1 global backbone DDoS scrubbing leveraging Lumen's massive AS3356 transit network to drop volumetric floods directly on core carrier routers. | **200+ Tbps** global Tier-1 backbone capacity; native BGP Flowspec & scrubbing | **Custom carrier / enterprise pricing** (Bundled with Lumen IP Transit or standalone BGP scrubbing) | **No permanent free tier**; network vulnerability & transit DDoS consultation |
| **[Radware (DefensePro & Cloud DDoS)](https://radware.com)** | **~$950M+ Market Cap** (NASDAQ: RDWR; $275M+ annual revenue) | ⚙️ Behavioral, zero-day L3–L7 DDoS mitigation combining **DefensePro** inline hardware/virtual appliances with **Cloud DDoS Protection** via BGP diversion. | Hybrid inline appliances (up to 400+ Gbps/unit) + **15+ Tbps** global cloud scrubbing | **Custom enterprise pricing** (Starts **~$2,000–$4,000+/month** for cloud tiers; appliance licensing) | **No permanent free tier**; interactive demo & emergency onboarding available |
