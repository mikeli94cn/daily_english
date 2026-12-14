On November 19, 2026, a new U.S. export control rule officially took effect to block remote access to advanced AI semiconductors through overseas data centers. Issued by the Department of Commerce's Bureau of Industry and Security (BIS), the rule closes a cloud computing loophole used by restricted entities to bypass physical chip export bans.

## Key Provisions of the New Rule

* **Remote Access Restrictions.** Companies in arms-embargoed countries (Country Group D:5, which includes China, Russia, Iran, North Korea, and Cuba) are restricted from remotely accessing significant volumes of advanced AI chips via connected cloud computing.
* **Third-Country Data Center Oversight.** Overseas data centers serving clients in restricted nations must identify their end users. Licenses are also required to export or reexport advanced AI chips to data center operators in specific transit and hosting countries, including Singapore, Malaysia, Thailand, Indonesia, and Brazil.
* **Chip Foundry Controls.** The rule limits the pathways that front-end chip fabricators and packaging companies can use to bypass presumptions of denial when producing advanced-node logic chips for designers in restricted destinations.
* **Commercial Exemptions.** Standard consumer functions, such as commercial recommender systems used by social media platforms and online retailers, are exempt from the new licensing requirements.
* **Formal Rescission of the Biden-Era Rule.** The regulation formally revokes the never-enforced January 2025 AI Diffusion Rule, eliminating its global country tiers, model weight controls, and Data Center Validated End User (VEU) provisions.

## Context and Recent Developments

* **The Nvidia and Megaspeed Fallout.** The rule was accelerated following scrutiny over Singapore-based data center operator Megaspeed International, which allegedly provided Chinese firms with remote access to U.S. chips housed in Malaysian facilities. The controversy coincided with the recent resignation of Nvidia CEO Jensen Huang amid a federal investigation into an alleged relationship with a former Megaspeed executive.
* **APEC Summit Remarks.** The rule went into effect on the same day President Donald Trump spoke at the APEC summit in Shenzhen, China, where he pushed back against broad international AI safety regulations, arguing that heavy-handed global rules would "stifle" the development of what the administration now officially terms "Super Intelligence" (SI).
* **Public Comment Period.** While the interim final rule is immediately enforceable as of November 19, 2026, BIS is accepting public comments on the revisions through January 19, 2027.

---

To navigate tightening U.S. export restrictions—including recent curbs targeting remote cloud access via third-party data centers—Chinese AI developers are pivoting heavily toward domestic chip designers led by Huawei, Cambricon, and Alibaba's T-Head, alongside domestic fabrication by SMIC.

Because U.S. export rules rely on the Foreign Direct Product Rule (FDPR), major non-U.S. foundries and chipmakers (such as Taiwan's TSMC and South Korea's Samsung) are also restricted from supplying advanced AI processors to China without U.S. licenses. As a result, China's viable compute supply relies almost entirely on its homegrown ecosystem rather than third-country suppliers.

## Top Chinese Domestic AI Chip Suppliers

Domestic vendors have rapidly captured market share, supplying over 40% of local AI server shipments as major models (such as DeepSeek and Qwen) optimize their software stacks to run natively on local silicon.

* **Huawei (HiSilicon).** The undisputed domestic leader, offering the Ascend 910B/910C accelerators and Atlas 950 supernode clusters. Backed by its proprietary CANN software ecosystem, Huawei is the primary choice for large-scale foundational model training.
* **Cambricon.** A publicly traded AI chip pioneer specializing in domain-specific architectures. Its Siyuan 590 and 690 series deliver high-throughput inference and training performance with Day-0 support for major domestic LLMs, and the company is included alongside Huawei on government-approved procurement lists.
* **Alibaba (T-Head / Pingtouge).** Alibaba’s semiconductor division develops high-end custom processors like the Zhenwu M890 PPU. These chips are tightly co-designed with Alibaba Cloud infrastructure to power large-model training and inference.
* **Baidu (Kunlunxin).** Spun off from Baidu’s internal AI chip unit, Kunlunxin produces the Kunlun P800 series, focusing on high architectural independence and broad compatibility for cloud and enterprise AI workloads.
* **Hygon Information Technology.** Leveraging x86 licensing and custom accelerator designs, Hygon builds the Shensuan (DCU) series, which is widely adopted in state-backed supercomputing and enterprise data centers.
* **Moore Threads.** Founded by former Nvidia executives, Moore Threads focuses on full-function general-purpose GPUs (such as the MTT S5000), prioritizing ease of migration and software ecosystem compatibility.
* **Biren Technology & MetaX.** Both firms design high-compute-density GPGPUs—such as Biren's BR100/BR166 series and MetaX's Xiyun C500/C600—tailored for data-center AI training and high-performance computing.
* **Enflame Technology.** Unlike GPGPU rivals, Enflame builds dedicated, non-CUDA-compatible AI accelerators paired with its in-house TopsRider software stack for cloud training and inference.

## Key Manufacturing & Non-U.S. Alternatives

* **Domestic Foundry (SMIC).** Because TSMC and Samsung are bound by U.S. licensing rules on advanced nodes, Semiconductor Manufacturing International Corporation (SMIC) is the critical bottleneck and enabler for China's AI chips, manufacturing domestic designs on its N+2 (~7nm-class) process.
* **Non-U.S. Global Alternatives.** Outside of China, viable non-Nvidia hardware options are largely U.S.-headquartered (such as AMD's Instinct MI300/325 series, Intel's Gaudi 3, Google TPUs, AWS Trainium, Cerebras, and SambaNova) or fabbed in Taiwan/South Korea. One notable non-U.S. challenger is Canada-based Tenstorrent (which designs open-source RISC-V AI processors like Wormhole and Blackhole), though advanced manufacturing still relies on global foundries subject to international export controls.

## Key Trade-Offs & Bottlenecks

| Factor | Current Reality for Chinese Alternatives |
| --- | --- |
| Software Ecosystem | Migrating away from Nvidia's CUDA requires heavy engineering, though frameworks like Huawei's CANN and native PyTorch/DeepSeek integrations have matured rapidly. |
| Power Efficiency | Domestic chips generally consume more power per FLOP than top-tier Nvidia Blackwell/Rubin hardware, prompting local governments to offer up to 50% electricity subsidies for data centers using domestic silicon. |
| Supply Capacity | SMIC's advanced fabrication lines run near maximum utilization (~93–96%), creating supply bottlenecks and long lead times for domestic chip designers. |

---

Semiconductor Manufacturing International Corporation (SMIC) is mainland China’s largest and most advanced pure-play semiconductor foundry, manufacturing integrated circuits for global and domestic chip designers.

## Company Overview

* **Core business.** Operates as a contract manufacturer (foundry) producing wafers and integrated circuits across process nodes ranging from 0.35 micron (350 nm) down to 7 nm, alongside design support, photomask manufacturing, and testing services.
* **Founding & headquarters.** Founded on April 3, 2000, by Zhang Rujing (Richard Chang). It is headquartered in Shanghai's Pudong New Area and legally incorporated in the Cayman Islands.
* **Leadership & ownership.** Led by Chairman Liu Xunfeng and Co-CEOs Zhao Haijun and Liang Mong Song. SMIC is partially state-owned, with major backing from China's state semiconductor fund (the "Big Fund") and Datang Telecom Group.
* **Stock listings.** Dual-listed on the Hong Kong Stock Exchange (SEHK: 0981) and the Shanghai Stock Exchange STAR Market (SSE: 688981).

## Operations & Financials

* **Manufacturing footprint.** Operates 200mm and 300mm wafer fabrication facilities across Shanghai, Beijing, Tianjin, and Shenzhen, supported by international customer service offices in the U.S., Europe, Japan, Taiwan, and Hong Kong.
* **Recent financial performance.** Driven by AI-related chip demand and higher wafer pricing, SMIC reported a 34% year-over-year surge in third-quarter revenue to a record $3.19 billion in November 2026, while more than doubling its quarterly net profit to $428.4 million.

## Strategic Position & Geopolitics

* **Role in China's tech sector.** Serves as the cornerstone of Beijing's semiconductor self-reliance strategy, supplying domestic firms like Huawei while also serving international customers such as Qualcomm, Broadcom, and Texas Instruments.
* **Sanctions & technology limits.** Placed on the U.S. Commerce Department's Entity List in 2020, SMIC is restricted from acquiring advanced American chipmaking tools and extreme ultraviolet (EUV) lithography machines. Despite these export controls—and while still trailing industry leaders like TSMC and Samsung—SMIC has successfully utilized older deep ultraviolet (DUV) equipment to produce 7 nm chips.

---

Several other major manufacturers produce chips for China, though none currently match SMIC’s advanced 7nm logic capabilities. Instead, they specialize in mature-node logic, memory chips, or power semiconductors.

### 1. Domestic Contract Foundries (Logic & Specialty Chips)

Like SMIC, these companies manufacture chips designed by other firms:

* **Hua Hong Semiconductor (Huahong Group).** Mainland China’s second-largest pure-play foundry. It focuses on mature and specialty processes (such as 28nm, 55nm, and 90nm) used in power management, automotive electronics, and smart cards rather than cutting-edge smartphone or AI processors.
* **Nexchip Semiconductor.** Based in Hefei, Nexchip is China’s third-largest foundry. It specializes in display driver ICs (DDIC), CMOS image sensors, and microcontrollers on mature nodes (55nm to 150nm).
* **CanSemi & SMEC (Xinlian Integrated).** Growing domestic foundries focusing on analog, mixed-signal, and power chips for automotive and industrial markets.

### 2. Domestic Memory Chip Makers (IDMs)

These companies both design and manufacture their own memory chips:

* **Yangtze Memory Technologies Corp (YMTC).** China’s leading producer of 3D NAND flash memory (used for data storage in phones, PCs, and servers). It has reached global competitiveness in high-layer 3D NAND despite U.S. export controls.
* **ChangXin Memory Technologies (CXMT).** China’s top manufacturer of DRAM (working memory for smartphones, servers, and AI systems). It has rapidly expanded its global market share and is actively developing High Bandwidth Memory (HBM) for domestic AI chips.

### 3. Domestic Power & Analog Manufacturers (IDMs)

* **China Resources Microelectronics (CR Micro) & Silan Microelectronics.** Both operate their own wafer fabs to produce MOSFETs, IGBTs, and sensors critical for electric vehicles (EVs), solar inverters, and home appliances.
* **Wingtech Technology.** Through its subsidiary Nexperia and its Shanghai-based Wingskysemi wafer fab, it produces massive volumes of automotive and discrete semiconductors.

### 4. Foreign Foundries Operating in or Supplying China

Because U.S. sanctions primarily target advanced AI chips and blacklisted entities (like Huawei), non-Chinese manufacturers still supply the vast majority of China’s standard chips:

* **Taiwanese & U.S. Foundries.** TSMC (which also operates a 16nm/28nm fab in Nanjing), UMC (which operates a fab in Xiamen), and GlobalFoundries manufacture chips for non-sanctioned Chinese design companies.
* **Foreign Fabs in China.** Samsung (in Xi'an) and SK Hynix (in Wuxi and Dalian) operate massive memory fabrication plants inside mainland China.

## Summary Comparison

| Company | Primary Focus | Process Capability | Role in Supply Chain |
| --- | --- | --- | --- |
| SMIC | Advanced & Mature Logic | Down to 7nm | Flagship foundry (AI, smartphones) |
| Hua Hong | Specialty & Power Logic | Mature (28nm+) | #2 foundry (automotive, power, IoT) |
| Nexchip | Display & Image Sensors | Mature (55nm+) | #3 foundry (panels, cameras) |
| YMTC | 3D NAND Flash Memory | Up to ~294 layers | Storage memory IDM |
| CXMT | DRAM & HBM Memory | LPDDR5X / DDR5 | Working memory IDM |

---

Cambricon Technologies (688256.SS) is a Beijing-based semiconductor company specializing in the research, design, and sale of artificial intelligence (AI) processor chips and supporting software. Often referred to as China's domestic rival to Nvidia, it supplies core AI compute hardware for cloud servers, edge devices, and terminal equipment.

## Core Business & Products

* **Cloud AI Chips:** Designs high-performance training and inference processors, notably the Siyuan series (such as the Siyuan 370 and Siyuan 590) used in data centers.
* **Edge & Terminal Processors:** Develops AI acceleration modules (e.g., Siyuan 220) and processor IP (Cambricon-1M/1H) integrated into smart devices and industrial servers.
* **Software Ecosystem:** Maintains proprietary development and inference platforms, including Cambricon NeuWare and MagicMind, to compete with Nvidia's CUDA.
* **Background:** Spun out of the Chinese Academy of Sciences (CAS) in March 2016 by brothers Chen Tianshi and Chen Yunji, the company went public on Shanghai's STAR Market in 2020.

## Stock & Financial Snapshot (Late 2026)

Following years of early R&D losses, Cambricon achieved a major financial turnaround driven by Chinese tech firms shifting toward domestic AI hardware amid U.S. export restrictions.

| Metric | Figure | Context / Period |
| --- | --- | --- |
| Share Price | CN¥934.00 | Close as of Nov 19, 2026 (52-week range: CN¥649.66 – CN¥1,620.00) |
| Market Cap | ~CN¥587.4B (~US$92B) | Mid-November 2026 |
| Q3 2026 Revenue | CN¥3.53 billion | Up 104.5% year-over-year |
| 9M 2026 Net Profit | CN¥3.72 billion | Up 131.5% year-over-year across the first nine months of 2026 |

## Key Market Dynamics & Risks

* **Domestic Demand:** Cambricon sits on China's government-approved AI hardware procurement list and supplies major domestic tech players, including ByteDance, Alibaba, and AI labs like DeepSeek.
* **Supply & Balance Sheet Pressures:** Scaling shipments faces bottlenecks from domestic foundry yields (such as SMIC's 7nm-class capacity) and high-bandwidth memory (HBM) shortages. In Q3 2026, inventory and supplier prepayments surged past nine-month revenue, weighing on operating cash flow and pulling the stock down from its June 2026 peak of CN¥1,620.
* **Customer Concentration:** Revenue remains heavily concentrated among a small group of top state-linked and hyperscale buyers.

---

## Tenstorrent

Tenstorrent is a next-generation computing company that builds computers for AI.

Tenstorrent is a privately held AI computing company led by renowned chip architect Jim Keller. Founded in 2016, the company designs open-source AI processors, high-performance RISC-V CPUs, and modular chiplets to compete with Nvidia in AI training and inference.

## Core Products & Technology

Tenstorrent builds full-stack AI hardware and software designed to be open, customizable, and scalable from single workstations to massive data centers.

* **AI Accelerators & Systems.** Their hardware lineup includes Wormhole and Blackhole AI chips, which power liquid-cooled workstations like the TT-QuietBox 2, compact desktop accelerators built with Razer, and enterprise Tenstorrent Galaxy servers.
* **RISC-V CPUs & Chiplets.** They develop high-performance RISC-V processor IP such as the TT-Ascalon series. Through the Open Chiplet Atlas (OCA) ecosystem, they enable customers to mix and match silicon chiplets across different vendors.
* **Open-Source Software.** Unlike proprietary GPU ecosystems, Tenstorrent relies on an open-source software stack hosted on Tenstorrent GitHub. Their MLIR-based compiler, TT-Forge, pre-maps data movement across independent Tensix cores and supports PyTorch 2.0.

## Funding, Valuation & Recent News

The company has attracted major backing from strategic and institutional investors, including Samsung, Hyundai Motor Group, Bezos Expeditions, Fidelity, and Eclipse Ventures.

* **Series E Funding.** In October 2026, Tenstorrent raised $1.5 billion in a Series E funding round, bringing its valuation to $6.2 billion.
* **Acquisition Interest.** Reports in October 2026 indicated that both Intel and Qualcomm held early talks to potentially acquire Tenstorrent as part of a dual-track financing and sale process.
* **Global Operations.** Headquartered in North America with major hubs in Toronto, Austin, and Santa Clara, the company employs roughly 800 people across offices in Belgrade, Seoul, Tokyo, and Bangalore.

---

It depends on the specific product, performance tier, and licensing method: Tenstorrent is strictly restricted by U.S. export controls from selling high-end AI hardware or proprietary IP to China, though its open-source software remains publicly accessible.

Because Tenstorrent operates major engineering hubs in the U.S. (Santa Clara and Austin) and relies on U.S.-origin semiconductor design tools and technology, its products are subject to the U.S. Department of Commerce’s Bureau of Industry and Security (BIS) Export Administration Regulations (EAR).

### 1. AI Hardware & Systems (Restricted)

* **Direct Sales & Shipments.** Under U.S. export rules covering Country Group D:5 (which includes China and Macau), companies cannot export, reexport, or transfer advanced AI chips and computing systems exceeding specific Total Processing Performance (TPP) thresholds without a special BIS license. High-end Tenstorrent accelerators (such as Blackhole-based systems and Galaxy servers) cannot be freely shipped to Chinese AI companies.
* **Cloud & Remote Access.** As of November 2026, BIS also tightened rules to close cloud-rental loopholes. Overseas data centers—including those in Southeast Asia—are now restricted from providing significant volumes of remote compute power using advanced U.S.-controlled AI chips to companies headquartered in China without a license.
* **Lower-Tier Hardware.** Older or lower-performance workstation cards (such as entry-level Grayskull or Wormhole cards) that fall below BIS performance thresholds may be eligible for export, provided the buyer is not on the U.S. Entity List and the hardware is not intended for restricted military or supercomputing end-uses.

### 2. Commercial IP Licensing (Restricted)

* **Proprietary Core & Chiplet IP.** While the base RISC-V instruction set is an open global standard not controlled by any single country, Tenstorrent’s commercial implementations—such as its TT-Ascalon RISC-V CPU designs and Tensix AI core IP—are proprietary commercial products. Exporting or licensing high-performance commercial chip IP to Chinese firms is subject to U.S. technology transfer restrictions and licensing requirements.

### 3. Open-Source Software (Generally Allowed)

* **Public Repositories.** Under the Export Administration Regulations, publicly available open-source software and code published without restriction (such as Tenstorrent’s TT-Forge compiler and software stack on GitHub) are generally not subject to export controls. Any developer globally can download, inspect, and use the public codebase.
* **Custom Support & Services.** Providing custom engineering services, non-public technical support, or bespoke software optimization to restricted Chinese AI entities would still be prohibited.
