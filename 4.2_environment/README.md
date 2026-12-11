
# REPORT — Environmental Impacts of Data Centres & Digital Platforms

> **Instructions**: Work in **pairs**. Use this template to write your 2–3 page Markdown report. Replace all prompts with your content and delete helper text.

First, choose:
- **One data‑centre operator** (e.g., AWS, Azure/Microsoft, Google, Equinix, Digital Realty, OVH) and
- **One digital platform** (e.g., YouTube, Instagram, Netflix, TikTok, X, or a generative‑AI service).

> Keep claims grounded in the companies’ published reports or reputable analyses. **Link and cite every number.**

---

## 1) Executive summary (≈150 words)
1) Executive Summary

This report examines the environmental impacts of Equinix, a global data-centre operator, and Netflix, a major digital streaming platform. Both companies depend on large-scale digital infrastructure, which requires electricity, cooling systems and other resources.

In 2025, Equinix consumed 8,300 GWh of electricity and achieved 96% renewable energy coverage. Its average Power Usage Effectiveness (PUE) improved to 1.37. However, its location-based Scope 2 emissions remained high at approximately 2.48 million tonnes of CO₂e [1].

Netflix reported total location-based emissions of 1,373,907 tonnes of CO₂e in 2025. It also reported that 99% of the electricity supporting its AWS cloud computing needs was carbon-free [2].

Equinix should increase locally generated renewable electricity and improve water efficiency. Netflix should introduce carbon-aware scheduling for non-urgent computing workloads and improve transparency about its indirect environmental impacts.
## 2) Case A — Data‑centre operator: <Operator name>

### 2.1 What they report (energy, carbon by scope, water)
According to Equinix's 2025 Sustainability Report, its environmental performance includes:

Energy consumption: Equinix consumed approximately 8,300 GWh of electricity in 2025 [1].

Renewable electricity: 96% of electricity consumption across its retail IBX data centres was covered by renewable energy [1].

Scope 1 emissions: Direct emissions were approximately 30,161 tonnes of CO₂e, including fuel use and refrigerant losses [1].

Scope 2 emissions (location-based): Approximately 2,478,700 tonnes of CO₂e, calculated using the average emissions intensity of local electricity grids [3].

Scope 2 emissions (market-based): Approximately 234,018 tonnes of CO₂e, reflecting contractual electricity purchasing arrangements [1].

Scope 3 emissions: Approximately 1,623,917 tonnes of CO₂e from indirect activities across its value chain [1].

Energy efficiency: Its average PUE improved from 1.39 in 2024 to 1.37 in 2025 [1].

Water efficiency: Equinix reported a global average Water Usage Effectiveness (WUE) of 0.91 [1].

Renewable energy agreements: Equinix had more than 1,400 MW of power purchase agreements under long-term contracts [1].

These figures show progress in renewable electricity procurement and energy efficiency, although electricity-related emissions and water consumption remain important challenges.

### 2.2 LB vs MB in practice (2–4 sentences)
Location-based (LB) emissions calculate electricity-related emissions using the average carbon intensity of the local electricity grid. Market-based (MB) emissions account for contractual electricity purchases, renewable energy certificates and power purchase agreements.

For engineering decisions, location-based emissions are particularly important because they show the environmental impact of operating in a particular region. Engineers can use this information to select locations with cleaner electricity grids and schedule flexible workloads during periods when electricity is less carbon-intensive.

Market-based accounting remains useful for understanding renewable electricity procurement, but it does not necessarily prove that electricity consumed at a particular location and time came directly from renewable sources.

Equinix also provides Green Power Reports and sustainability information to help customers understand their infrastructure's energy consumption, renewable energy coverage and emissions [1].


### 2.3 Risks & trade‑offs (grid & water) (≈1 paragraph)
Equinix faces an important challenge when selecting locations for new data centres. Facilities need to be close to customers to reduce latency and improve connectivity, but some locations have more carbon-intensive electricity grids than others. Choosing a low-carbon region could reduce emissions but may increase network distance and latency. The International Energy Agency reports that data-centre electricity demand increased by 17% in 2025, placing additional pressure on electricity infrastructure and grid connections [4].

Water consumption is another important consideration. Evaporative cooling systems can reduce electricity consumption but require water to remove heat. Air-cooled systems use less direct water but may require more electricity, particularly in hot climates. This creates a trade-off between energy efficiency and water conservation. Equinix should therefore consider local water availability, seasonal temperatures and peak-day demand when selecting cooling technologies. Its global WUE reporting demonstrates the importance of monitoring water efficiency across different facilities [1].
## 3) Case B — Digital platform: <Platform name>

### 3.1 What’s public (policies, metrics)
Netflix publishes an annual Environmental, Social and Governance (ESG) report containing information about its emissions, sustainability policies and environmental initiatives.

Its 2025 environmental disclosures include:

Scope 1 emissions: 38,379 tonnes of CO₂e [2].

Scope 2 emissions (location-based): 41,284 tonnes of CO₂e [2].

Scope 2 emissions (market-based): 160 tonnes of CO₂e [2].

Scope 3 emissions (location-based): 1,294,244 tonnes of CO₂e [2].

Total location-based emissions: 1,373,907 tonnes of CO₂e [2].

Scope 3 emissions represent the largest part of Netflix's reported environmental footprint. These include purchased goods and services, business travel and content production activities.

Netflix aims to reduce its emissions by approximately 50% by 2030 compared with its target baseline. It also aims to match its remaining emissions through investments in verified climate solutions [2].

Netflix uses Amazon Web Services (AWS) for cloud storage and computing. According to its 2025 ESG report, 99% of the electricity supporting its cloud computing needs was carbon-free through AWS electricity sourcing and efficiency initiatives [2].

Another important initiative is Netflix Open Connect. This content-delivery network places servers closer to internet users through partnerships with internet service providers. Netflix also improves video encoding and bitrate efficiency to deliver high-quality video using less data [2].
### 3.2 Operational realities & carbon‑aware opportunities (≈1 paragraph)
Netflix's main digital workloads include video streaming, cloud computing, content storage, recommendation systems and data delivery. Streaming requires electricity across data centres, networks and user devices.

One realistic improvement would be to introduce carbon-aware scheduling for non-urgent computing tasks. For example, background analytics, software testing and data processing could be scheduled in regions or periods where electricity has a lower location-based carbon intensity. This could reduce emissions without affecting live streaming or the viewing experience.

Netflix already uses Open Connect to distribute content closer to users. Its servers operate in more than 6,000 locations across over 175 countries, helping reduce the distance content must travel [2]. Continuing to improve video compression and server efficiency would also reduce unnecessary data transmission.

The International Energy Agency identifies flexible data-centre operations and improved energy management as important approaches to managing increasing electricity demand [4].
### 3.3 Water awareness (3–5 sentences)
Netflix relies on external cloud infrastructure, particularly AWS, for storage and computing. It also operates Open Connect servers in internet service providers' data centres across more than 6,000 locations in over 175 countries [2].

Water consumption may therefore occur indirectly through the data centres and electricity systems supporting its digital services. Netflix's public environmental disclosures do not provide a comprehensive, separately quantified water footprint for all its cloud and content-delivery infrastructure.

This creates a transparency gap because data centres may operate in regions experiencing water stress. Netflix should work with its infrastructure providers to obtain site-level WUE, total water consumption and information about local water availability.

It should also disclose peak-day water requirements where possible, since cooling demand can increase during periods of high temperatures. These measures would make its indirect environmental impact easier to assess.

## 4) Two concrete recommendations (≈150–200 words total)
Recommendation for Equinix

Equinix should prioritise increasing the proportion of renewable electricity supplied through regional power purchase agreements. It should also expand site-level reporting of location-based emissions and water consumption. This would allow customers to make better decisions about where to locate their IT infrastructure and help Equinix reduce its dependence on renewable energy certificates that are not directly linked to local electricity generation. Improving cooling efficiency and using recycled water where possible would also help reduce environmental pressure.

Recommendation for Netflix

Netflix should introduce carbon-aware scheduling for non-urgent computing workloads, moving flexible activities towards regions and periods with lower electricity carbon intensity. It should maintain its existing Open Connect and video-encoding improvements to minimise unnecessary data transmission. Netflix should also publish more detailed information about water consumption and location-based emissions associated with AWS and its content-delivery infrastructure. These improvements would increase transparency and reduce environmental impacts without negatively affecting streaming quality.
## References (numbered list with links)
[1] Equinix (2026). 2025 Sustainability Report.
https://www.equinix.com/about/sustainability/annual-report

[2] Netflix (2026). 2025 Environmental, Social and Governance Report.
https://financialfilings.com/filings/netflix-inc/environmental-social-information/2026/75596379/

[3] Equinix (2026). Environmental and Social Information 2025 — CDP Corporate Questionnaire.
https://financialfilings.com/filings/equinix-inc/environmental-social-information/2026/75587591/

[4] International Energy Agency (2026). Data Centre Electricity Use Surged in 2025.
https://www.iea.org/news/data-centre-electricity-use-surged-in-2025-even-with-tightening-bottlenecks-driving-a-scramble-for-solutions

Glossary
LB: Location-based emissions, calculated using average local electricity-grid emissions.

MB: Market-based emissions, calculated using contractual electricity purchasing arrangements.

WUE: Water Usage Effectiveness, measuring water consumption relative to IT energy use.

PUE: Power Usage Effectiveness, measuring total data-centre energy against IT equipment energy.

Scope 1: Direct emissions from sources controlled by an organisation.

Scope 2: Indirect emissions from purchased electricity, heating and cooling.

Scope 3: Other indirect emissions across an organisation's value chain.
