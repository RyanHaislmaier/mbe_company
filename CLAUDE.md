# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a **strategic planning and business development repository** for founding a deep-tech semiconductor materials startup: **Epitaxial Oxide Platform GmbH** - the world's first commercial MBE (Molecular Beam Epitaxy) foundry for complex oxide thin films (BaTiO₃/SrTiO₃) on 300mm silicon substrates.

**Not a software project** - this repository contains business plans, funding applications, technical specifications, and strategic documents for building a physical semiconductor materials company.

## Project Structure

```
mbe_company/
├── CLAUDE.md                             # This file - project guidance for Claude
├── archive/
│   └── scripts/
│       └── download_funding_guide.py     # Archived utility scripts
├── contacts/
│   ├── conference_leads/                 # Conference speaker contacts
│   ├── databases/
│   │   └── customer_contacts_database.csv
│   ├── PRIORITY_SALES_TARGETS.md
│   └── Sales_Playbook_2025.html
├── documents/
│   ├── business_plans/
│   │   ├── SPRIND_Business_Plan.html     # €1M SPRIND grant application
│   │   └── SPRIND_Presentation_Oxide_MBE_Foundry.html
│   ├── setup_guides/
│   │   ├── AI_System_Setup_Guide_for_Roman.html
│   │   └── Claude_Code_Setup_Guide_for_Ranju.html
│   ├── technical_specs/
│   │   └── 20251008_technical_specs.txt  # Master technical specification
│   └── PDI_Legal_Boundary_Analysis.html
├── meeting_notes/                        # Meeting transcripts and notes
├── research/
│   ├── funding/
│   │   ├── Complete_Funding_Roadmap.html
│   │   ├── European_Deep_Tech_Funding_Guide_2025_2026.html
│   │   ├── European_Funding_Guide.html
│   │   ├── European Deep-Tech Hardware Funding.pdf
│   │   └── European Deep.docx
│   ├── market_intelligence/              # Market research reports
│   └── vendor_analysis/                  # MBE equipment vendor comparisons
```

## Core Technology

### What We're Building
- **Material**: Epitaxial BaTiO₃ (Barium Titanate) and SrTiO₃ (Strontium Titanate) thin films
- **Substrate**: 300mm silicon wafers (semiconductor industry standard)
- **Process**: TTIP-based Metal-Organic Molecular Beam Epitaxy (MOMBE)
- **Applications**: Silicon photonics modulators, quantum computing substrates, ferroelectric devices

### Key Technical Differentiator
**TTIP (Titanium Tetra-isopropoxide) precursor** instead of traditional e-beam titanium evaporation:
- **Self-regulated stoichiometric growth**: Ti:Ba ratio automatically controlled within ±2%
- **No magnetic interference**: Unlike e-beam sources which disrupt RHEED monitoring
- **300mm scalability**: Gas-phase delivery enables wafer-scale uniformity (<3% variation)
- **Reproducibility**: Molecular precision vs. solid-state flux variations

### Process Parameters (from technical_specs.txt)
```
Growth Temperature: 650-700°C (optimal)
TTIP Flux: 1.0-3.0 × 10⁻⁷ Torr
Ba Flux: 1.2-4.0 × 10⁻⁷ Torr (slight excess for self-regulation)
O₂ Partial Pressure: 1-5 × 10⁻⁶ Torr
Growth Rate: 0.1-0.5 nm/min
Target Film Quality: ε_r > 300, loss < 1 dB/cm @ 1310nm
```

## Business Model

### Revenue Model
- **Wafer foundry service**: €10-25K per 300mm wafer
- **Target production**: 2-10+ wafers/day per chamber
- **Revenue potential**: €5-25M annually per chamber at full utilization

### Target Markets (TAM)
1. **Silicon Photonics**: €3.7B market, 29.5% CAGR
2. **Quantum Computing**: Multi-billion € emerging market
3. **Ferroelectric Devices**: €2-5B market, 15-25% CAGR

### Competitive Landscape
**ZERO commercial competition** - no vendor currently offers epitaxial complex oxides on 300mm Si as a commercial service. This is the core strategic opportunity.

## Development Timeline (18-Month SPRIND Pilot)

### Phase 1: Lab Demonstration (Months 1-6)
- TTIP delivery system build and test
- Growth on small substrates (25mm)
- Stoichiometry confirmation via XRD, RBS
- Self-regulation window mapping

### Phase 2: Process Scale-Up (Months 7-12)
- 150mm wafer demonstration
- Reproducibility study (30+ runs)
- Device integration tests
- IP filing (process patents)

### Phase 3: 300mm Transition (Months 13-18)
- Komponenten MBE system deployment
- 300mm growth demonstration
- Full characterization suite
- Customer qualification

## Equipment Strategy

### Primary Vendor: Komponenten GmbH
- **Website**: https://www.mbe-komponenten.de/about/about-us/
- **Rationale**: "Really know their physics, such nice work" - superior German engineering
- **Budget**: €1.0-1.5M for custom 300mm-capable system
- **Lead time**: 14-20 months from order to full operation
- **Challenge**: EFEM (Equipment Front End Module) integration for 300mm automation

### Alternative Vendors (if Komponenten unavailable)
- DCA Instruments
- Veeco
- SVT Associates (for source components)

## Funding Strategy

### Current Phase: SPRIND Application
- **Request**: €1M over 18 months
- **Budget breakdown**:
  - Equipment: 75-92% (€750-900K)
  - Personnel: 21-27% (€215-270K)
  - IP Protection: 5-8% (€55-80K)
  - Operations: 4-7% (€40-70K)

### Three-Tranche Milestone Structure
1. **Tranche 1 (€400K, Months 0-6)**: Company formation + equipment order
2. **Tranche 2 (€400K, Months 6-12)**: Process transfer + first wafers
3. **Tranche 3 (€200K, Months 12-18)**: Customer qualification + revenue

### Parallel Funding Pursued
- KMU-innovativ: €400K
- ZIM cooperation: €250K
- Early customer development: €100K
- **Total leverage**: 1.8× (€1.8 raised per €1 SPRIND)

### Post-SPRIND Path
- **Series A target**: €10-15M (Months 18-24)
- **Target investors**: Vsquared, PhotonVentures, Intel Capital, Applied Ventures
- **Alternative**: IPCEI program for scaling capital (€50-200M)

## Key Documents Reference

### Technical Specifications (documents/technical_specs/20251008_technical_specs.txt)
The **master technical document** containing:
- Process chemistry and physics explanations
- Equipment specifications (line-by-line)
- Growth sequence SOPs
- Comparison vs. e-beam Ti sources (problematic Riber system)
- Komponenten vendor engagement plan
- Risk mitigation strategies
- Cost estimates and vendor relationships

**Reference this document** when discussing technical details, equipment, or process development.

### SPRIND Business Plan (documents/business_plans/SPRIND_Business_Plan.html)
Comprehensive business case including:
- Executive summary and value proposition
- Market analysis (€3.7B silicon photonics market)
- 5-year financial projections (€2M → €120M revenue)
- Team and hiring roadmap
- Risk analysis and mitigation strategies

### AI Setup Guides (documents/setup_guides/)
Documents the **Claude Pro + Desktop Commander MCP** workflow for startup development:
- 6-step setup process (~30 minutes)
- Project Knowledge base management
- Research and document generation workflows
- Power user tips and troubleshooting

**This is meta-documentation** showing how Claude AI is being used to accelerate business development.

### Funding Research (research/funding/)
Contains European funding program guides, roadmaps, and reference materials:
- Complete_Funding_Roadmap.html - Multi-year funding strategy
- European_Funding_Guide.html - EU programs overview
- European Deep-Tech Hardware Funding.pdf - Reference document

### Market Intelligence (research/market_intelligence/)
Market research reports for target segments:
- BTO silicon photonics analysis
- Ferroelectric memory industry analysis
- Kepler Computing research
- MBE 300mm market research

### Vendor Analysis (research/vendor_analysis/)
MBE equipment vendor comparisons and research:
- MBE 300mm equipment research
- Vendor comparison 2025

## Common Tasks & Workflows

### Research Tasks
When asked to research markets, competitors, or technologies:
1. Search for recent data (2023-2025)
2. Cross-reference with project knowledge documents
3. Synthesize into actionable insights
4. Create structured HTML/markdown reports

### Document Generation
When creating business documents:
1. Reference existing documents for consistency (tone, data points)
2. Use HTML format for presentations (see existing .html files as templates)
3. Include specific metrics from financial projections
4. Cite sources and maintain professional tone

### Technical Writing
When drafting technical content:
1. Reference documents/technical_specs/20251008_technical_specs.txt for process parameters
2. Use precise scientific terminology (e.g., "TTIP-based MOMBE" not "oxide deposition")
3. Include quantitative specs (temperatures, pressures, uniformity targets)
4. Address both research and manufacturing perspectives

### Funding Applications
When working on grant/investor materials:
1. Align with SPRIND Business Plan structure and metrics
2. Emphasize: (a) zero competition, (b) demonstrated capability, (c) market validation
3. Include milestone-based structure (common in EU funding)
4. Highlight EU Chips Act alignment and technological sovereignty

## Strategic Context

### Market Timing: Critical Window
**"Why Now?"** - If we execute within 18-24 months: 5-10 year first-mover advantage. If delayed 2+ years: window closes as competitors emerge or customers build in-house.

### Competitive Moat
1. **Technical expertise**: World-class TTIP-based oxide MBE capability (tacit knowledge)
2. **Process IP**: File patents on self-regulated growth, buffer layers, 300mm designs
3. **Customer lock-in**: Qualification cycles create switching costs
4. **Scale advantages**: Multi-chamber foundry more cost-effective than in-house

### Risk Management Philosophy
- **Technical risks**: LOW (proven process, vendor mitigation)
- **Market risks**: LOW-MEDIUM (demand validated, but need LOIs)
- **Financial risks**: MEDIUM (deep-tech hardware challenging for VCs)
- **Mitigation**: De-risk via SPRIND milestones before Series A

## EU Policy Alignment

### EU Chips Act Contribution
- **Materials innovation**: Complex oxides for advanced packaging
- **Supply chain security**: European source for critical semiconductor materials
- **Ecosystem support**: Enables European PIC and quantum industries
- **Job creation**: 60-100 direct jobs by Year 5, 180-500 indirect

### Strategic Importance
**Technological sovereignty** - Europe completely lacks commercial complex oxide epitaxy capability, creating dependency in €10B+ markets (photonics, quantum, advanced semiconductors).

## 5-Year Vision

### Revenue Trajectory
| Year | Chambers | Wafers/Year | Revenue | Team Size |
|------|----------|-------------|---------|-----------|
| 1    | 1        | 150-300     | €2-4M   | 4-6       |
| 2    | 2        | 500-800     | €6-12M  | 8-12      |
| 3    | 4        | 1,200-2,000 | €15-30M | 15-25     |
| 4    | 6-8      | 2,500-4,000 | €30-60M | 30-45     |
| 5    | 10+      | 4,000-6,000 | €60-120M| 60-100    |

### Key Assumptions
- ASP: €12-15K per wafer (conservative; premium pricing €20-25K validated)
- Utilization: Ramps from 30% (Year 1) to 70% (Year 5)
- Gross margin: Expands from 45% → 75% as scale improves
- Customer concentration: Top 3 = 60-70% initially, diversifying over time

## Important Notes for Claude

### This is NOT a Software Repository
- No build commands, no test suites, no CI/CD
- "Development" means business development, not software development
- Primary outputs: Documents (business plans, technical specs, presentations)

### Research Verification
Always verify critical information independently:
- Financial projections (check math)
- Grant deadlines and requirements (check official sources)
- Market size claims (validate with recent data)
- Technical specifications (cross-reference with literature)

### Audience Awareness
Documents may be for different audiences:
- **SPRIND**: Government agency, focus on breakthrough innovation + economic impact
- **VCs**: Focus on market size, scalability, exit potential
- **Customers**: Focus on technical capability, quality, delivery timelines
- **Equipment vendors**: Focus on specifications, requirements, feasibility

### Confidentiality
All documents marked CONFIDENTIAL - do not reference publicly or share information outside secure channels.

## Quick Reference: Key Metrics

- **Funding request**: €1M (SPRIND, 18 months)
- **Equipment cost**: €1.0-1.5M (Komponenten MBE system)
- **Target wafer price**: €10-25K
- **Market size**: €3.7B (silicon photonics), multi-billion € (quantum)
- **Competition**: ZERO commercial vendors
- **Timeline**: 18 months to first commercial revenue
- **5-year revenue target**: €60-120M
- **Economic leverage**: 300-750× return on SPRIND investment

## Contact & Next Steps

- **Primary contact**: Technical founder (world-class oxide MBE expertise)
- **Location options**: Dresden, Munich, or Stuttgart (Germany)
- **SPRIND submission**: Via sprind.org/en/new-project/
- **Status**: Pre-incorporation, SPRIND application in preparation