# MBE Vendor Comparison for 300mm Oxide Epitaxy
**Last Updated: December 2025**

## Executive Summary

**CRITICAL UPDATE:** Komponenten has publicly announced 300mm capability with their OCTOPLUS 1000 system. This changes the competitive landscape significantly.

**NEW COMPETITOR ALERT:** La Luce Cristallina (Austin, TX) has announced 200mm BTO wafers using RF sputtering (NOT MBE) with DCA equipment. They are taking orders for Q1 2026 delivery. This is the first commercial BTO-on-Si product at scale.

---

## Vendor Ranking (Updated December 2025)

| Rank | Vendor | 300mm Capability | Oxide Expertise | Recommendation |
|------|--------|------------------|-----------------|----------------|
| **1** | **Komponenten** | ✅ CONFIRMED (OCTOPLUS 1000) | ✅ Excellent (TTIP expertise) | **PRIMARY CHOICE** |
| 2 | DCA Instruments | ✅ M-Series Production MBE | ✅ World leader in Oxide MBE | Strong alternative |
| 3 | Riber | ✅ ROSIE system | ✅ BTO/STO specific | Has e-beam Ti issues |
| 4 | Veeco | ❌ No 300mm MBE (MOCVD only) | ⚠️ Limited oxide focus | Not recommended |
| 5 | Evatec | N/A (PVD only) | ⚠️ Sputtering, not epitaxial | Different approach |

---

## Detailed Vendor Analysis

### 1. KOMPONENTEN GmbH (Germany) - **PRIMARY RECOMMENDATION**

**Website:** https://www.mbe-komponenten.de/

**System:** OCTOPLUS 1000

#### Technical Specifications (from website):
- **Substrate Size:** 300mm silicon wafer (or other substrates with adapter)
- **Chamber ID:** 1000 mm
- **Base Pressure:** < 5×10⁻¹¹ mbar
- **Substrate Heater:** >1000°C (suitable for deoxidizing 300mm Si)
- **Bakeout:** Up to 200°C
- **Cooling:** LN2 or other cooling liquid

#### Source Capabilities:
- E-beam evaporators (DN300CF ports for horizontal EBV 300-1000 cm³)
- Effusion cells
- Valved crackers
- Sublimation sources
- Gas sources (critical for TTIP delivery!)

#### Unique Advantages:
- **50% more material output** than conventional 300mm systems
- **Material-efficient geometry:** Can grow 1.3mm Si epilayer from 2.3 kg charge
- Fully automated wafer handling
- Face-down transfer geometry
- Load lock for 10 substrates
- **In-situ monitoring:** RHEED, BFM, QCM, band-edge thermometry, ellipsometry

#### Roman's Intelligence (from meeting Dec 2025):
- Already sold a 12" (300mm) system to undisclosed non-Chinese company
- Dr. Karl Eberl confirmed capability in direct conversation
- Extensive simulation work on flux uniformity
- Expert expertise in Si and SiGe growth
- Planning to install 200mm tool at PDI in 2026, scale to 300mm in 2027

**Status:** ✅ CONFIRMED 300mm CAPABILITY
**Budget Estimate:** €1.0-1.5M
**Lead Time:** 14-20 months

---

### 2. DCA INSTRUMENTS (Finland)

**Website:** https://dca.fi/

**System:** M-Series Production MBE

#### Technical Specifications:
- **Substrate Size:** Up to 300mm (12")
- **Applications:** Metal/metal-oxide growth on silicon
- **Sources:** E-beams, effusion cells, crackers, RF plasma, ion sources

#### Key Strengths:
- **World leader in Oxide MBE** (self-described)
- Systematically developed oxide technology since 1993
- Oxygen-resistant substrate heating
- Oxygen-resistant sources
- Hundreds of UHV systems installed globally
- Specialists in Quantum Computing materials

#### Concerns:
- Now partnering with La Luce Cristallina (competitor)
- Equipment used for competitor's RF sputtering approach

**Status:** ✅ 300mm capability confirmed
**Budget Estimate:** €1.2-2.0M (estimate)

---

### 3. RIBER (France)

**Website:** https://www.riber.com/

**System:** ROSIE (Riber Oxide Silicon Epitaxy)

#### Technical Specifications:
- **Substrate Size:** 300mm silicon wafers
- **Compliance:** Fully SEMI standard compliant
- **Automation:** Fully automated

#### Target Applications:
- BTO/STO epitaxy on silicon
- Electro-optic modulators
- Electric vehicles
- Beyond-CMOS
- Quantum computing

#### Recent Developments:
- New US customer order (quantum computing) - 2025
- Partnership with Denmark's NQCP (quantum)
- French government funding (€1.1M) for 300mm pilot line
- Revenue €41.2M in 2024 (+4.8% YoY)

#### Known Issues (from technical_specs.txt):
- **E-beam Ti source problems:** Rastering causes RHEED disruption
- Magnetic field interference even with mu-metal shielding
- This is why TTIP-based approach (Komponenten) is superior

**Status:** ✅ 300mm capability, but has technical limitations
**Budget Estimate:** €1.5-2.5M (estimate)

---

### 4. VEECO (USA)

**Website:** https://www.veeco.com/

#### MBE Systems:
- GENxplor (R&D)
- GEN10 (3" wafers)
- GENxcel (compound semiconductors)
- GEN20 (flexible, all compound semiconductors)
- GEN200 (multi-wafer production)
- GEN2000 (high volume production)
- GEN20-Q (quantum devices)

#### 300mm Capability:
- **MOCVD:** Propel 300 system (GaN on 300mm Si)
- **MBE:** NO 300mm MBE system found

#### Assessment:
Veeco is strong in III-V MBE but does NOT appear to have 300mm oxide MBE capability. Their 300mm solutions are MOCVD-based.

**Status:** ❌ No 300mm MBE for oxides
**Recommendation:** Not suitable for this application

---

### 5. EVATEC (Switzerland)

**Website:** https://evatecnet.com/

**Technology:** PVD (sputtering) and PEALD, NOT MBE

#### Capabilities:
- Thin film deposition equipment
- PVD sputtering systems
- PEALD modules
- CLUSTERLINE 200 family

#### Assessment:
Evatec makes PVD equipment, not MBE. Their sputtering approach cannot achieve the epitaxial quality needed for high-performance BTO. Similar approach to La Luce Cristallina but different equipment.

**Status:** ❌ Not MBE - different technology
**Recommendation:** Not applicable for epitaxial growth

---

## COMPETITOR ANALYSIS: La Luce Cristallina

**CRITICAL - This is now a direct competitor**

**Website:** https://lalucecristallina.com/

**Founders:**
- Alex Demkov, CEO (UT Austin Professor, oxide epitaxy expert)
- Agham Posadas, Co-founder

**Technology:** RF Sputtering (NOT MBE)
- Uses "off-axis RF sputtering"
- Crystal-on-glass BaTiO₃ on silicon
- Claims scalable manufacturing: "multiple 200mm wafers per day"

**Product:**
- 200mm BaTiO₃ wafers
- Announced September 2025
- Orders being taken for Q1 2026 delivery
- New fabrication facility in Austin, TX
- Equipment from DCA Instruments

**Technical Claims:**
- Pockels coefficient: 119 pm/V (100nm film with MgO buffer)
- 20x better than LiNbO₃
- Foundry-compatible

**Competitive Assessment:**
| Factor | La Luce Cristallina | Your MBE Approach |
|--------|---------------------|-------------------|
| Technology | RF Sputtering | TTIP-based MOMBE |
| Epitaxial Quality | Moderate | Superior |
| Stoichiometry Control | Limited | Self-regulated (±2%) |
| Film Quality | Good | Excellent |
| Wafer Size | 200mm | 300mm (target) |
| In-situ Monitoring | Limited | Full RHEED |
| Scalability | Multiple wafers/day | Lower throughput, higher quality |
| Location | Austin, TX (USA) | Germany (EU) |

**Your Competitive Advantages:**
1. **300mm capability** (vs their 200mm)
2. **True epitaxial growth** via MBE (vs sputtering)
3. **Self-regulated stoichiometry** with TTIP
4. **European location** - EU Chips Act advantages
5. **Superior film quality** for high-performance devices

---

## Technology Comparison: MBE vs Sputtering for BTO

| Parameter | MBE (TTIP) | RF Sputtering |
|-----------|------------|---------------|
| Epitaxial Quality | Excellent | Moderate |
| Defect Density | <10⁴ cm⁻² | Higher |
| Stoichiometry Control | ±2% (self-regulated) | ±5-10% |
| RHEED Monitoring | Yes | No |
| Growth Rate | 0.1-0.5 nm/min | Faster |
| Throughput | Lower | Higher |
| Film Uniformity | <3% across 300mm | Variable |
| Equipment Cost | €1-2M | Lower |
| Operating Cost | Higher | Lower |

**Conclusion:** MBE produces higher quality films suitable for demanding applications (quantum, high-speed modulators). Sputtering may be adequate for less demanding applications.

---

## Recommended Strategy

### Short-term (2025-2026):
1. **Primary vendor:** Komponenten OCTOPLUS 1000
2. **Engage now** - Roman should contact Dr. Karl Eberl directly
3. **PDI collaboration:** Use 200mm Komponenten tool at PDI in 2026 for process development
4. **Monitor La Luce Cristallina** - understand their customer base and positioning

### Medium-term (2026-2027):
1. **300mm transition** based on PDI learnings
2. **Differentiate on quality** vs La Luce Cristallina's throughput approach
3. **Target high-performance applications** (quantum, high-speed modulators)
4. **EU market focus** - leverage EU Chips Act and European customers

### Competitive Positioning:
- **NOT** a direct competitor to La Luce Cristallina on volume
- **Position as premium supplier** for high-performance applications
- **300mm scale advantage** for foundry integration
- **European sovereignty** narrative for EU customers

---

## Sources

- Komponenten OCTOPLUS 1000: https://www.mbe-komponenten.de/mbe-systems/octoplus-1000/
- DCA M-Series: https://dca.fi/products/uhvsystems/m-series-metal-oxide-production-mbe/
- Riber ROSIE: https://www.semiconductor-today.com/news_items/2025/sep/riber-nqcp-190625.shtml
- La Luce Cristallina: https://www.prnewswire.com/news-releases/la-luce-cristallina-launches-200-mm-batio-wafer-to-support-telecommunications-and-data-center-demands-302557036.html
- Veeco: https://www.veeco.com/technologies-and-products/mbe-systems/
