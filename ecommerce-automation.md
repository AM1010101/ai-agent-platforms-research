# E-commerce Backroom AI Agent Platforms

Research date: May 22, 2026

## Scope

This report evaluates AI agent platforms for procurement, replenishment, inventory management, pricing, and marketplace operations across Amazon, eBay, Shopify, and adjacent ERP/SCM systems.

Priority criteria:

- Autonomous or semi-autonomous support for sourcing, ordering, stock balancing, fulfillment, and pricing
- ERP, SCM, PIM, and marketplace integration
- Evidence of real deployment in retail or supply-chain environments
- Pricing transparency and practical procurement considerations

## Executive Takeaways

- For enterprise-scale inventory and supply-chain operations, the strongest current platforms are `Blue Yonder`, `Oracle Fusion SCM/Procurement AI Agents`, `SAP Joule + Ariba/SCM`, `RELEX`, and `Peak`.
- For marketplace-specific dynamic pricing and seller automation, `Feedvisor`, `Shopify Sidekick + Marketplace Connect`, and related workflow tools matter more than general enterprise suites.
- For horizontal browser and task automation, `Zapier Agents` and `MultiOn` are useful accelerators, but they are not substitutes for a real planning or merchandising platform.
- In negotiations, buyers should separate vendors into three classes:
  - enterprise operational suites
  - marketplace specialists
  - horizontal agent builders

## Platform Landscape

| Platform | Category | Best fit | Autonomy level | Pricing model | Evidence depth |
| --- | --- | --- | --- | --- | --- |
| Blue Yonder AI Agents | Enterprise suite | Large retailers, manufacturers, multi-enterprise planning and fulfillment | High for planning and recommendations; selective execution | Custom enterprise | Strong |
| Oracle Fusion SCM / Procurement AI Agents | Enterprise suite | Source-to-pay, SCM, retail supply collaboration inside Oracle estate | High for embedded procurement and SCM tasks | Subscription plus AI agent/tokens structure | Medium |
| SAP Joule / Joule Agents | Enterprise suite | Procurement, sourcing, supplier management, SAP-centered workflows | Medium-high, especially with Joule Studio | Base AI included; Premium AI paid | Medium |
| RELEX Solutions | Enterprise suite | Retail forecasting, replenishment, markdown optimization | Medium-high for optimization and execution support | Custom enterprise | Strong |
| Peak Agentic Inventory / Merchandising | Enterprise suite | Inventory, purchasing, merchandising, pricing decisions | High in narrow retail use cases | Custom enterprise | Medium-strong |
| Feedvisor | Marketplace specialist | Amazon/Walmart dynamic pricing, Buy Box, margin protection | High for pricing, lower for back-office orchestration | Demo / custom | Medium |
| Shopify Sidekick + Marketplace Connect | Marketplace specialist | SMB/mid-market merchants using Shopify as hub | Medium | Sidekick included with Shopify; app-based marketplace costs | Medium |
| Zapier Agents | Horizontal agent builder | Lightweight glue across apps, alerts, workflow delegation | Medium | Free, Pro, Enterprise | Strong for pricing transparency |
| MultiOn | Browser automation | Browser-native agent execution for niche operational tasks | Medium-high for web actions, low for governance | API/beta pricing not public | Weak-medium |
| o9 Solutions | Enterprise suite | Supply-chain planning, scenario modeling, agentic planning | Medium-high | Custom enterprise | Medium |
| Adept | Horizontal workflow platform | Enterprise web/software workflow execution | Medium-high | Custom enterprise | Weak-medium |

## Decision Matrix

Scores below are an analytical assessment from public materials, not vendor claims.

| Platform | Procurement | Inventory | Dynamic pricing | Marketplace execution | ERP integration | Overall fit |
| --- | --- | --- | --- | --- | --- | --- |
| Blue Yonder | 4 | 5 | 4 | 2 | 4 | 5 |
| Oracle Fusion AI Agents | 5 | 4 | 3 | 2 | 5 | 5 |
| SAP Joule | 5 | 4 | 2 | 2 | 5 | 4 |
| RELEX | 3 | 5 | 4 | 2 | 4 | 4 |
| Peak | 4 | 5 | 4 | 2 | 4 | 4 |
| Feedvisor | 1 | 3 | 5 | 5 | 2 | 4 for marketplace sellers |
| Shopify + Marketplace Connect | 2 | 4 | 2 | 5 | 2 | 4 for Shopify-led merchants |
| Zapier Agents | 2 | 2 | 1 | 3 | 4 | 3 |
| MultiOn | 1 | 1 | 1 | 4 | 1 | 2 |
| o9 | 4 | 4 | 3 | 1 | 4 | 4 |
| Adept | 2 | 2 | 1 | 3 | 3 | 2 |

## Platform Analysis

### 1. Blue Yonder AI Agents

**Why it matters**

Blue Yonder is one of the clearest enterprise examples of agentic AI being embedded into real supply-chain planning, warehouse, transportation, and collaboration workflows.

**Relevant capabilities**

- AI agents for warehouse decisioning, transportation precision, and multi-enterprise demand/supply planning
- Cognitive solutions and supply-chain knowledge graph positioning
- Strong planning and fulfillment orchestration posture
- Mobile access to AI-agent recommendations and actions

**Pricing**

- Custom enterprise pricing
- Typically sold as broader supply-chain transformation program, not a point tool

**Security/compliance**

- Public marketing is stronger on platform architecture than public certification detail
- Buyers should request product-specific security package, data residency options, and audit logging details during procurement

**Known implementations / ROI**

- `Electrolux Group`: order processing lead times reduced from `2-3 days` to `2-3 hours`, supplier reliability around `99%`, and `94%` unit fill rate with less inventory
- `Discount Tire`: public case study cites AI-driven forecasting and replenishment improvements, though not with quantified ROI in the summary
- Forrester-commissioned material claims `524% ROI` for Blue Yonder SaaS planning customers, but that is commissioned research, not an independent public benchmark

**Negotiation notes**

- Very strong for complex physical supply chains
- Usually too large and expensive for SMB marketplace sellers

**SWOT**

- Strengths: Strongest public narrative around real AI agents in supply chain; excellent planning depth; strong enterprise credibility
- Weaknesses: Expensive and heavyweight; limited native marketplace seller focus
- Opportunities: Can replace spreadsheet-heavy planning and exception management across large retail networks
- Threats: Long implementations; buyers may need major process change to realize value

### 2. Oracle Fusion SCM / Procurement AI Agents

**Why it matters**

Oracle is increasingly aggressive in embedding AI agents directly into procurement and supply-chain workflows rather than selling AI as a separate experiment.

**Relevant capabilities**

- Procurement agents such as `Autonomous Sourcing Assistant`, `Purchase Order Status Advisor`, `Research Suppliers with AI`, and requisition assistants
- SCM agents and agentic apps including `Sourcing Command Center`
- Oracle Retail Supply Chain Collaboration with supplier and risk workflows

**Pricing**

- Oracle publishes a global Fusion Cloud price list and explicitly references AI agent services and additional token pools
- In practice pricing is still negotiated by user/employee metric, cloud module, and token needs

**Security/compliance**

- Oracle enterprise-cloud compliance posture is mature, but buyers should demand the specific product addendum for AI agents, retention rules, and customer-data isolation terms

**Known implementations / ROI**

- Public evidence is better on breadth of embedded agents than on mature customer ROI for the newest autonomous agents
- `Retraced` shows Oracle AI infrastructure being used for supplier lifecycle management and product compliance
- Oracle cites third-party research that AI can cut basic procurement tasks by up to `80%`, but that is a market statistic, not a direct Oracle customer metric

**Negotiation notes**

- Best fit when procurement and SCM already run on Oracle Fusion
- Less compelling as a standalone AI layer if the customer is not already in Oracle applications

**SWOT**

- Strengths: Deep embedded workflow position; broad procurement agent catalog; strong ERP/SCM integration
- Weaknesses: Public proof for newest agents is still developing; pricing is hard to normalize
- Opportunities: High leverage for Oracle customers because workflow, data, and permissions are already in-platform
- Threats: Can be beaten by best-of-breed planning vendors on forecasting depth or by lighter tools on speed of adoption

### 3. SAP Joule / Joule Agents

**Why it matters**

SAP is turning Joule into a cross-process AI layer tied to SAP process expertise, SAP Knowledge Graph, and SAP Business Data Cloud. It is especially relevant for procurement-led organizations already using Ariba and SAP ERP.

**Relevant capabilities**

- Joule embedded across procurement, sourcing, supplier management, and supply chain
- Joule Agents and Joule Studio for custom agents
- Procurement assistant and contract assistant patterns
- Role-based access to AI inside SAP workflows and some third-party process steps

**Pricing**

- `Joule Base` is included in cloud subscriptions for baseline AI capabilities
- `Joule Premium` is an added paid tier

**Security/compliance**

- SAP positions Joule as enterprise-grade with governance and compliance, but buyers should ask for exact product compliance coverage by module and region

**Known implementations / ROI**

- SAP procurement materials claim users can complete procurement tasks `50% faster`
- SAP also reports `50%` faster information retrieval and navigation/transaction tasks in procurement use cases
- Public customer reference material includes `Uniper` using custom AI agents to automate routine tasks

**Negotiation notes**

- Strong incumbent advantage in SAP-heavy procurement estates
- Buyers should ask which capabilities are included in Base versus Premium, and which require Joule Studio or extra services

**SWOT**

- Strengths: Tight SAP process context; built-in procurement positioning; easier trust path for SAP customers
- Weaknesses: Public ROI evidence is thinner than Blue Yonder or RELEX; marketplace execution is weak
- Opportunities: Good fit for procurement-led transformations that want less standalone tooling
- Threats: If the customer uses non-SAP systems heavily, value can dilute quickly

### 4. RELEX Solutions

**Why it matters**

RELEX is one of the strongest practical platforms for retail forecasting, replenishment, markdown optimization, and omnichannel inventory balancing. It is less about flashy agents and more about getting hard retail math right.

**Relevant capabilities**

- Demand forecasting, replenishment, inventory optimization
- Price and markdown optimization
- Omnichannel planning and promotional forecasting
- Operational focus on availability, spoilage reduction, and inventory turns

**Pricing**

- Custom enterprise pricing

**Security/compliance**

- Public certifications are not prominent in the marketing materials reviewed; request the formal security pack during diligence

**Known implementations / ROI**

- `Merza`: `2%` combined availability increase across stores and DCs
- `Matas`: `15%` improvement in inventory turnover ratio
- `The Vitamin Shoppe`: omnichannel forecasting and inventory optimization improvements
- RELEX markdown case studies show practical gains in inventory clearance and profit retention, even where exact percentages vary by retailer

**Negotiation notes**

- Strong for buyers who care more about forecast quality and inventory economics than generic agent branding
- Often a better fit than broad ERP AI if the main pain is retail planning

**SWOT**

- Strengths: Strong retail-specialist math; credible public outcomes; practical omnichannel inventory fit
- Weaknesses: Less broad than Oracle/SAP on procurement workflows; not a browser/action agent platform
- Opportunities: High ROI in merchandising, replenishment, and markdown-heavy retail
- Threats: Can be displaced if buyer insists on a single mega-suite standard

### 5. Peak Agentic Inventory / Merchandising

**Why it matters**

Peak has one of the clearest agentic merchandising and inventory narratives for retail. It explicitly positions agents to negotiate with suppliers, place orders, and optimize stock and pricing within guardrails.

**Relevant capabilities**

- Agentic Inventory Management
- Agentic Merchandising
- PO Management Agent
- Dynamic pricing and markdown optimization
- Scenario planning across procurement, production, and fulfillment

**Pricing**

- Custom pricing
- Sold as enterprise AI / decision-intelligence program

**Security/compliance**

- Public security details are lighter than large enterprise suites; buyers should request formal DPA, hosting model, identity model, and audit controls

**Known implementations / ROI**

- Peak says its inventory agent can deliver analysis in `minutes instead of days` and reaction time `15x` faster than traditional approaches
- Peak states agents can autonomously negotiate with suppliers, place purchase orders, manage existing orders, and replenish locations
- `CMOStores.com` case study reports `5%` revenue growth, `25%` increase in click-to-transaction, `11.2%` increase in session values, and `2x` recommended product purchases

**Negotiation notes**

- Strong challenger for retailers wanting faster time-to-value than a mega-suite
- Evidence is strongest in retail and merchandising, weaker outside those domains

**SWOT**

- Strengths: Clear retail use cases; explicit autonomous purchasing/replenishment language; practical pricing and inventory focus
- Weaknesses: Smaller vendor than SAP/Oracle/Blue Yonder; lighter public security detail
- Opportunities: Attractive for focused retail modernization without full ERP replacement
- Threats: Can face credibility questions in very large, highly regulated enterprises

### 6. Feedvisor

**Why it matters**

Feedvisor is one of the more relevant tools when the objective is not enterprise planning but protecting margin and Buy Box performance on marketplaces such as Amazon and Walmart.

**Relevant capabilities**

- AI-powered repricing
- Inventory-aware price optimization
- Marketplace consistency across Amazon and Walmart
- Price elasticity modeling and demand-curve optimization

**Pricing**

- Public self-serve pricing not shown in reviewed materials
- Demo / sales-led pricing

**Security/compliance**

- Public compliance detail is limited in the reviewed materials

**Known implementations / ROI**

- Feedvisor cites dynamic pricing designed to avoid destructive price wars
- Public content references external research that AI-driven dynamic pricing can improve margins `5-10%` and revenue `2-5%`, but that statistic is not a Feedvisor-specific case study

**Negotiation notes**

- Strong fit for Amazon-first sellers where pricing speed and margin protection matter more than deep ERP orchestration
- Weak fit if buyer needs procurement automation or enterprise inventory planning

**SWOT**

- Strengths: Clear marketplace pricing specialization; Buy Box and margin focus; practical seller language
- Weaknesses: Narrow scope; limited public pricing and security transparency
- Opportunities: Can produce fast wins in marketplace economics
- Threats: Easy for broader commerce stacks or native marketplace tooling to displace in lower-complexity accounts

### 7. Shopify Sidekick + Marketplace Connect

**Why it matters**

For Shopify-led merchants, this combination provides a practical operating layer for marketplace selling without requiring a separate enterprise suite.

**Relevant capabilities**

- Sidekick can answer inventory questions, generate ShopifyQL queries, navigate the admin, and build Flow automations
- Marketplace Connect syncs catalog, orders, listings, and inventory across `Amazon`, `eBay`, `Walmart`, and `Target Plus`
- Marketplace Connect can route Amazon fulfillment and automatically switch from `FBA` to `FBM` when FBA inventory is depleted

**Pricing**

- Sidekick is included with Shopify
- Marketplace Connect is app-based; total cost depends on Shopify plan and marketplace app setup

**Security/compliance**

- Shopify has a mature commerce security posture, but procurement teams should still request enterprise security documentation if data scope is significant

**Known implementations / ROI**

- Public case-study evidence for Sidekick in backroom procurement/inventory is still relatively light
- Product documentation shows strong practical workflow coverage for merchant operations

**Negotiation notes**

- Excellent operational hub for SMB and mid-market multichannel merchants
- Not a replacement for enterprise procurement or sophisticated retail planning

**SWOT**

- Strengths: Low friction; strong marketplace connectivity; included AI assistant; good merchant usability
- Weaknesses: Shallow procurement depth; limited advanced pricing and planning relative to specialists
- Opportunities: Good for standardizing Amazon/eBay/Walmart operations inside Shopify
- Threats: Operational complexity can outgrow Shopify-native tooling

### 8. Zapier Agents

**Why it matters**

Zapier Agents is useful as a low-cost orchestration layer for repetitive back-office work across many systems. It is especially useful for teams that need alerts, app handoffs, and simple autonomous task execution without a full enterprise transformation.

**Relevant capabilities**

- Agent runs across `8,000+ apps`
- Can be triggered from Zaps and can use live data sources and web browsing
- Good fit for exception handling, order/admin follow-up, data sync, and lightweight procurement coordination

**Pricing**

- `Free`: `400` activities per month
- `Pro`: `1,500` activities per month at `$33.33/month` billed annually
- `Enterprise`: contact sales

**Security/compliance**

- Enterprise plan includes audit-log language
- Buyers should validate enterprise app restrictions and data-governance fit; Zapier notes some enterprise restrictions are not supported out of the box for Agents

**Known implementations / ROI**

- Zapier customer stories show ecommerce brands scaling order-data automation and fulfillment workflows
- `Vendasta`: `$1M` recovered revenue, `282+` days of work saved, and `1,200` minutes saved daily through automation and AI
- Flow Digital customer story describes AI automation to clean and sync order data in real time for ecommerce fulfillment

**Negotiation notes**

- Excellent for cheap experimentation and glue logic
- Poor fit for core planning, pricing science, or strategic procurement by itself

**SWOT**

- Strengths: Transparent pricing; low barrier to adoption; huge app ecosystem
- Weaknesses: Limited domain intelligence; governance and scale constraints compared with enterprise suites
- Opportunities: Useful orchestration layer around ERP, Shopify, CRM, and support systems
- Threats: Teams may mistake automation breadth for true planning depth

### 9. MultiOn

**Why it matters**

MultiOn is best understood as a browser-action layer for web tasks, not an inventory or pricing platform. It is relevant when a team wants an agent to operate websites that do not expose good APIs.

**Relevant capabilities**

- Natural-language browser automation
- Secure remote sessions with proxy support
- Chrome extension for local interaction
- Structured web data scraping
- Parallel agent model

**Pricing**

- Public standard pricing was not visible in reviewed materials
- API-led / beta-style commercial posture

**Security/compliance**

- Documentation discusses isolated sessions and secure remote sessions, but public enterprise compliance detail is limited

**Known implementations / ROI**

- Public ecommerce-specific case studies are thin
- Best used as an enabling layer inside a broader stack

**Negotiation notes**

- Useful for scraping competitor sites, filling portal workflows, or handling browser-only supplier/marketplace tasks
- Not a system of record and not a substitute for ERP/SCM integration

**SWOT**

- Strengths: Practical browser execution; useful where APIs are missing
- Weaknesses: Thin public compliance and ROI evidence; beta posture; high governance risk if overused
- Opportunities: Can automate brittle marketplace and supplier-portal tasks that other tools cannot touch
- Threats: Browser changes, bot protection, and governance concerns can break production value quickly

## Secondary Watchlist

### o9 Solutions

- Strong planning platform with growing agentic AI narrative
- Public materials emphasize enterprise knowledge graph modeling, scenario planning, and agentic planning
- Good fit for large planning organizations, but public backroom buying/selling examples are less direct than RELEX or Blue Yonder

### Adept

- Repositioned as an enterprise agentic workflow platform rather than a model company
- Public site emphasizes accurate and reliable software/web workflows
- Relevant as an execution layer, not as a planning or retail optimization suite

## Procurement Archetypes

### Enterprise Retail / Manufacturing

Best fits:

- `Blue Yonder`
- `Oracle Fusion AI Agents`
- `SAP Joule`
- `RELEX`
- `Peak`

### Marketplace-Heavy Seller

Best fits:

- `Feedvisor`
- `Shopify Sidekick + Marketplace Connect`
- `Zapier Agents` as workflow glue

### Browser-Dependent or API-Poor Workflows

Best fits:

- `MultiOn`
- `Adept`

These should usually be paired with a real source of truth for inventory and procurement.

## Vendor Negotiation Questions

- Which actions are truly autonomous versus merely recommended?
- Can the platform create or change purchase orders, supplier communications, or marketplace listings without human approval?
- Which ERP, WMS, PIM, and marketplace connectors are production-ready today?
- How are pricing guardrails enforced to prevent margin destruction or compliance violations?
- What public customer outcomes exist for inventory turns, fill rate, stockouts, spoilage, or working capital?
- What is included in base pricing, and what incurs extra token, activity, or professional-services cost?
- What audit trail exists for every agent action?

## Bottom Line

- `Blue Yonder` is the strongest large-enterprise operational AI story in this market.
- `Oracle` and `SAP` are strongest when buyers already run their core processes on those suites.
- `RELEX` and `Peak` are high-interest specialists for retail planning, replenishment, and pricing.
- `Feedvisor` is the sharpest marketplace pricing specialist in this set.
- `Shopify + Marketplace Connect` is the most practical lighter-weight multichannel operating hub.
- `Zapier Agents` and `MultiOn` are useful enablers, but they should not be mistaken for full supply-chain or merchandising platforms.

## Sources

- Blue Yonder AI agents: https://blueyonder.com/why-blue-yonder/ai-and-machine-learning/ai-agents
- Blue Yonder Electrolux case study: https://blueyonder.com/customers/electrolux-group
- Blue Yonder AI agents / knowledge graph announcement: https://media.blueyonder.com/blue-yonder-transforms-supply-chain-management-with-new-ai-agents/
- Blue Yonder ROI study: https://media.blueyonder.com/switching-to-saas-based-planning-solutions-yields-a-524-return-on-investment-for-blue-yonder-customers/
- Oracle SCM AI features list: https://docs.oracle.com/en/cloud/saas/fusion-ai/aiafl/ai-scm.html
- Oracle AI agents for supply chain: https://www.oracle.com/news/announcement/ai-world-oracle-ai-agents-help-supply-chain-leaders-boost-operational-efficiency-2025-10-15/
- Oracle procurement page: https://www.oracle.com/erp/procurement/
- Oracle AI in procurement: https://www.oracle.com/ae/scm/ai-in-procurement/
- Oracle retail supply chain collaboration: https://www.oracle.com/news/announcement/retailers-help-mitigate-risk-with-oracles-ai-driven-supply-chain-collaboration-2026-01-11/
- Oracle price list reference: https://www.oracle.com/ae/a/ocom/docs/corporate/pricing/oracle-fusion-cloud-global-price-list.pdf
- SAP Joule agents: https://www.sap.com/products/artificial-intelligence/ai-agents.html
- SAP AI for procurement: https://www.sap.com/products/spend-management/ai-for-procurement.html
- SAP procurement tasks faster with Joule: https://www.sap.com/use-cases/complete-procurement-tasks-faster-with-joule
- SAP Joule in Ariba: https://help.sap.com/docs/joule/capabilities-guide/joule-in-sap-ariba-solutions
- RELEX Merza case study: https://www.relexsolutions.com/resources/case-merza/
- RELEX Matas inventory turnover: https://www.relexsolutions.com/news/matas-optimizes-and-improves-inventory-turnover-ratio-with-relex/
- RELEX Vitamin Shoppe case study: https://www.relexsolutions.com/resources/case-the-vitamin-shoppe/
- RELEX markdown optimization examples: https://www.relexsolutions.com/case-studies/suomalainen-kirjakauppa-markdown/
- Peak agentic inventory management: https://peak.ai/agentic-inventory-management/
- Peak agentic merchandising: https://peak.ai/agentic-merchandising/
- Peak PO Management Agent: https://peak.ai/us/agentic-merchandising/po-management-agent/
- Peak pricing solution: https://peak.ai/solutions/demand-planning/pricing/
- Peak CMOStores case study: https://peak.ai/hub/success-story/cmostores-com/
- Feedvisor repricer: https://feedvisor.com/amazon-repricer/
- Feedvisor AI repricing article: https://feedvisor.com/resources/e-commerce-strategies/feedvisors-algorithmic-repricing-difference/
- Shopify Sidekick app page: https://apps.shopify.com/built-in-features/sidekick
- Shopify Sidekick help: https://help.shopify.com/en/manual/shopify-admin/productivity-tools/sidekick/help-and-guidance
- Shopify Marketplace Connect overview: https://help.shopify.com/en/manual/online-sales-channels/marketplace-connect/index
- Shopify Marketplace Connect product management: https://help.shopify.com/en/manual/online-sales-channels/marketplaces/marketplace-connect/products/manage
- Shopify Marketplace Connect fulfillment: https://help.shopify.com/en/manual/online-sales-channels/marketplaces/marketplace-connect/manage-orders/fulfillment
- Shopify Marketplace Connect product page: https://www.shopify.com/marketplace-connect/
- Zapier pricing: https://zapier.com/pricing
- Zapier Agents usage: https://help.zapier.com/hc/en-us/articles/26559132765325-How-is-Zapier-Agents-usage-measured
- Zapier build-an-agent docs: https://help.zapier.com/hc/en-us/articles/24393442652557-Build-an-agent-in-Zapier-Agents
- Zapier start-an-agent-from-a-Zap: https://help.zapier.com/hc/en-us/articles/35859160812685-Start-an-agent-from-a-Zap
- Zapier customer stories: https://zapier.com/customer-stories
- Zapier Vendasta story: https://zapier.com/customer-stories/vendasta
- Zapier Flow Digital ecommerce story: https://zapier.com/blog/flow-digital-scaled-ecommerce-brand-orders-with-ai-automation
- MultiOn docs: https://docs.multion.ai/welcome
- MultiOn quick start: https://docs.multion.ai/quick-start
- MultiOn sessions: https://docs.multion.ai/learn/sessions
- Adept home page: https://www.adept.ai/
- o9 Hormel news: https://o9solutions.com/news/o9-goes-live-at-hormel-foods-to-modernize-planning-across-the-companys-global-supply-chain-network
- o9 Davos/agentic planning article: https://o9solutions.com/articles/davos-insights-turning-vuca-into-value-with-neuro-symbolic-ai
