# Awesome AI for AEC Delivery [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](#contributing)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/natnew/AI-for-AEC-Delivery?style=social)](https://github.com/natnew/AI-for-AEC-Delivery/stargazers)
[![Last commit](https://img.shields.io/github/last-commit/natnew/AI-for-AEC-Delivery)](https://github.com/natnew/AI-for-AEC-Delivery/commits)
[![Contributors](https://img.shields.io/github/contributors/natnew/AI-for-AEC-Delivery)](https://github.com/natnew/AI-for-AEC-Delivery/graphs/contributors)

> A curated list of tools, platforms, datasets, research and standards that help **architects, engineers and builders** apply **Artificial Intelligence** across the full Architecture, Engineering & Construction (AEC) lifecycle, from first sketch to operating asset. It includes dedicated sections on **Agentic AI**, **Spatial AI** and **Physical AI**.

AEC is a physical, regulated, safety-critical industry. This list treats **trust, traceability and professional responsibility** as core concerns. Every section assumes that a qualified human stays accountable for what gets built.

---

## How This List Is Organised

<details>
<summary>Click to expand</summary>

The taxonomy has **five layers**. Each layer builds on the one below it:

```mermaid
flowchart BT
    F["① Foundations<br/>learning · communities · media"]
    D["② Data & Interoperability<br/>openBIM · IFC · USD · graphs · APIs"]
    subgraph P["③ AI Paradigms"]
        direction LR
        SP["👁️ Spatial AI<br/><i>perceive the built world</i>"]
        AG["🧠 Agentic AI<br/><i>reason & act in software</i>"]
        PH["🦾 Physical AI<br/><i>act on site</i>"]
        SP --> AG --> PH
        PH -. "as-built feedback" .-> SP
    end
    L["④ Lifecycle Applications<br/>plan · design · engineer · build · operate"]
    G["⑤ Trust & Governance<br/>standards · ethics · evaluation"]
    F --> D --> P --> L --> G
```

**A mental model:** think of an AI-enabled project as a body.
- **Spatial AI** is the *eyes*. It turns scans, photos and drawings into structured geometry and meaning.
- **Agentic AI** is the *brain and the office hands*. It reasons over models, codes and documents, and it operates design software through tools.
- **Physical AI** is the *site hands*. Robots and autonomous machines carry out work in the real world.
- **Data & Interoperability** is the *nervous system*. It carries information between all three.
- **Governance** is the *conscience*. It decides what the body is allowed to do and who answers for it.

### Paradigm × Lifecycle Map

Use this table to jump to the right section for your stage of delivery.

| | Plan & Feasibility | Design | Engineer & Analyse | Construct | Operate & Maintain |
|---|---|---|---|---|---|
| **Generative / Predictive AI** | [Site & feasibility](#site-feasibility--massing) | [Generative design](#generative--computational-design) | [Simulation surrogates](#engineering-analysis--simulation) | [Scheduling & cost](#planning-scheduling--cost) | [Building performance](#building-operations--asset-intelligence) |
| **Agentic AI** | [Zoning & permitting](#permitting-codes--compliance) | [MCP servers for design tools](#mcp-servers-for-aec-tools) | [Code compliance agents](#permitting-codes--compliance) | [Construction document agents](#documents-drawings--knowledge) | [Asset copilots](#building-operations--asset-intelligence) |
| **Spatial AI** | [Geospatial & city data](#geospatial--city-scale) | [Floor plan understanding](#drawing--floor-plan-understanding) | [Scan-to-BIM](#scan-to-bim--3d-understanding) | [Progress monitoring](#site-progress--quality-monitoring) | [Reality-captured twins](#reality-capture--neural-reconstruction) |
| **Physical AI** | [Survey drones](#drones--legged-inspection) | [Robotic fabrication](#robotic-fabrication--digital-construction) | [Simulation & world models](#simulation-world-models--robot-learning) | [Site robotics](#on-site-construction-robotics) | [Inspection robots](#drones--legged-inspection) |

**Legend:** 🟢 open source · 💼 commercial · 📄 paper · 📊 dataset · 🎓 learning resource

</details>

---

## BIM Primer: From Client Brief to Building Operations & Asset Intelligence

<details>
<summary>Click to expand</summary>

> New to AEC, or coming from AI or software? This one-page primer explains what BIM is, how a building moves from an idea to an operating asset, who is involved at each stage, and why complexity peaks where it does. It is the context you need before applying AI anywhere in this list.

### CAD & BIM: From Geometry to Information

CAD supports the creation and manipulation of precise 2D drawings and 3D geometric models. BIM extends beyond geometric representation to incorporate structured information, object relationships and collaborative workflows throughout an asset's lifecycle. Both remain integral to modern AEC delivery, with AI increasingly enabling automated drawing interpretation, parametric model generation, model editing and interoperability.

```mermaid
flowchart TB
    CAD["<b>CAD</b> · Computer-Aided Design<br/><i>2D drawings · 3D geometry · parametric authoring</i>"]
    BIM["<b>BIM</b> · Building Information Modelling<br/><i>information-rich objects · coordination · asset data</i>"]
    subgraph AI["AI-Enabled AEC Delivery"]
        direction LR
        AG["🧠 Agentic AI<br/><i>reason & act</i>"]
        SP["👁️ Spatial AI<br/><i>understand space</i>"]
        PH["🦾 Physical AI<br/><i>interact with assets</i>"]
    end
    CAD --> BIM --> AI
```

<sub>A conceptual information flow, not a strict sequence: CAD and BIM also run in parallel and exchange data in both directions.</sub>

### What BIM Means

**BIM = Building Information Modelling.** Each word matters:

- **Building:** any built asset, not only buildings. The same approach is used for bridges, railways, tunnels, utilities and campuses.
- **Information:** the most important word. A BIM object carries data as well as shape: what the element *is*, its material, fire rating, cost, manufacturer, carbon, and maintenance schedule.
- **Modelling:** the collaborative *process* of creating, coordinating and maintaining that information across the asset's whole life. In ISO 19650 the "M" is effectively also **Management**.

BIM is a **process, not a piece of software**. A BIM model is a shared database of intelligent objects (walls, doors, beams, ducts) linked by relationships, such as "this door is in this wall, on this level, in this fire compartment". Each discipline authors its own model, and these are combined into a **federated model** inside a **Common Data Environment (CDE)**. 4D (time and sequencing) and 5D (cost) are widely used extensions. Higher "dimensions", such as sustainability or building operations & asset intelligence, are defined inconsistently around the world.

> **Analogy for software people:** BIM is to a building what a shared, version-controlled codebase is to a software product. Many contributors work in their own modules (disciplines). Changes are merged into one source of truth (the federated model). Automated checks catch conflicts (clash detection, rule checking). The "release" (handover) has to come with documentation that operations teams can actually use.

### The Lifecycle at a Glance

The stages below follow the [RIBA Plan of Work 2020](https://www.architecture.com/knowledge-and-resources/resources-landing-page/riba-plan-of-work), the UK standard. Other countries use similar phases; in the US, AIA phases run Schematic Design → Design Development → Construction Documents → Bidding → Construction Administration.

```mermaid
flowchart TB
    C(["👤 Client need"])
    subgraph DEFINE["① DEFINE"]
        direction LR
        L0(["👤 client leads"]) -.- S0["<b>0</b> Strategic Definition<br/><i>Is building the answer?</i>"] --> S1["<b>1</b> Preparation & Briefing<br/><i>brief · budget · site · team</i>"]
    end
    subgraph DESIGN["② DESIGN"]
        direction LR
        L2(["✏️ architects lead"]) -.- S2["<b>2</b> Concept Design<br/><i>options · massing</i>"] --> S3["<b>3</b> Spatial Coordination<br/><i>disciplines aligned · planning</i>"] --> S4["<b>4</b> Technical Design<br/><i>details · specs · tender</i>"]
    end
    subgraph BUILD["③ BUILD"]
        direction LR
        L5(["🏗️ contractors lead"]) -.- S5["<b>5</b> Manufacturing & Construction<br/><i>fabricate · assemble · inspect</i>"] --> S6["<b>6</b> Handover<br/><i>as-built · O&M data</i>"]
    end
    subgraph OPERATE["④ OPERATE"]
        direction LR
        L7(["🔧 building operations & asset intelligence teams lead"]) -.- S7["<b>7</b> Use<br/><i>operate · maintain · adapt</i><br/>⏳ 30–60+ years"]
    end
    N(["♻️ refurbish · reuse · end of life<br/>lessons feed the next client need"])
    C --> DEFINE --> DESIGN --> BUILD --> OPERATE -.-> N
```

The design and construction stages usually take **2–5 years**. The **Use** stage lasts for **decades**, and that is where most of a building's whole-life cost and carbon sits. This is why getting information *through* handover matters so much.

### How Information Flows (ISO 19650)

<details>
<summary>Click to expand</summary>

[ISO 19650](https://www.iso.org/standard/68078.html) defines information as a chain. The client's requirements flow down to the delivery team. A **Project Information Model (PIM)** grows during design and construction. At handover it becomes the **Asset Information Model (AIM)** that operations teams rely on.

```mermaid
flowchart LR
    OIR["<b>OIR</b><br/>Organisational<br/>Information Requirements"]
    AIR["<b>AIR</b><br/>Asset Information<br/>Requirements"]
    PIR["<b>PIR</b><br/>Project Information<br/>Requirements"]
    EIR["<b>EIR</b><br/>Exchange Information<br/>Requirements"]
    PIM[("<b>PIM</b><br/>Project Information Model<br/><i>stages 2–6</i>")]
    AIM[("<b>AIM</b><br/>Asset Information Model<br/><i>stage 7</i>")]
    OIR --> AIR
    OIR --> PIR --> EIR --> PIM
    AIR --> AIM
    PIM == "handover" ==> AIM
    AIM -. "lessons & data inform the next project" .-> OIR
```

</details>

### Who Does What

<details>
<summary>Click to expand</summary>

Delivering a building takes dozens of professions and often hundreds of companies. The matrix below is **indicative**: roles shift with the procurement route (traditional, design & build, integrated project delivery) and the country.

**Legend:** 🟩 leads · 🟨 major contributor · ⬜ consulted / occasional · blank = not usually involved

| Role | 0 Strategic | 1 Brief | 2 Concept | 3 Spatial Coord. | 4 Technical | 5 Construction | 6 Handover | 7 Use |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| Client / asset owner | 🟩 | 🟩 | 🟨 | 🟨 | ⬜ | ⬜ | 🟨 | 🟩 |
| Project manager | 🟨 | 🟩 | 🟩 | 🟩 | 🟩 | 🟩 | 🟩 | ⬜ |
| **Architect (lead designer)** | ⬜ | 🟨 | 🟩 | 🟩 | 🟩 | 🟨 | ⬜ | ⬜ |
| Planning consultant | ⬜ | 🟨 | 🟨 | 🟨 | | | | |
| Structural / civil engineer | | ⬜ | 🟨 | 🟩 | 🟩 | 🟨 | ⬜ | |
| Building services (MEP) engineer | | ⬜ | 🟨 | 🟩 | 🟩 | 🟨 | 🟨 | ⬜ |
| Cost consultant / quantity surveyor | 🟨 | 🟩 | 🟨 | 🟨 | 🟨 | 🟩 | 🟨 | |
| Specialists (fire, façade, acoustics, sustainability) | | ⬜ | 🟨 | 🟨 | 🟨 | ⬜ | ⬜ | |
| Information / BIM manager | | 🟨 | 🟨 | 🟩 | 🟩 | 🟩 | 🟩 | ⬜ |
| Main contractor | | | ⬜ | ⬜ | 🟨 | 🟩 | 🟩 | |
| Specialist subcontractors & fabricators | | | | ⬜ | 🟨 | 🟩 | 🟨 | ⬜ |
| Building control / approving authority | | | ⬜ | 🟨 | 🟨 | 🟨 | 🟩 | |
| Building operations & asset intelligence team | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | ⬜ | 🟩 | 🟩 |
| Occupants / end users | ⬜ | ⬜ | ⬜ | | | | ⬜ | 🟩 |

</details>

### Where Architects Come In

<details>
<summary>Click to expand</summary>

- **Stage 0–1, often earlier than people expect.** Architects run feasibility studies and help the client turn a *need* into a *brief*. Sometimes the answer is "don't build; refurbish".
- **Stages 2–4, the lead designer.** Architects turn the brief into spatial form. They coordinate the wider design team (engineers and specialists) and usually prepare the planning application. Most authored BIM content in these stages is architectural, structural and MEP.
- **Stage 5, role depends on procurement.** In traditional contracts the architect often acts as *contract administrator*, inspecting work and certifying payments. In design & build, the architect may be *novated* to work for the contractor.
- **Stages 6–7, typically light involvement.** This is a known weakness. Design intent and rationale often do not reach the people who run the building.

</details>

### Technical Complexity Across the Lifecycle

Model detail and the number of people involved both grow quickly. Complexity peaks during construction, when design, fabrication, logistics and safety all meet on a live site.

| Stage | Typical model detail* | Technical complexity | Cost of change | Key BIM outputs | Where AI helps |
|---|---|:-:|:-:|---|---|
| 0 Strategic Definition | Site and context data | ▰▱▱▱▱ | ▰▱▱▱▱ | Business case, OIR | [Site & feasibility](#site-feasibility--massing), [Geospatial](#geospatial--city-scale) |
| 1 Preparation & Briefing | Massing, site constraints | ▰▱▱▱▱ | ▰▱▱▱▱ | Brief, EIR, budget | [Permitting & codes](#permitting-codes--compliance) |
| 2 Concept Design | LOD 100–200 | ▰▰▱▱▱ | ▰▱▱▱▱ | Concept model, design options | [Generative design](#generative--computational-design), [AI visualisation](#ai-visualisation--rendering) |
| 3 Spatial Coordination | LOD 200–300 | ▰▰▰▱▱ | ▰▰▱▱▱ | Coordinated federated model, planning drawings | [Simulation](#engineering-analysis--simulation), [MCP agents](#mcp-servers-for-aec-tools) |
| 4 Technical Design | LOD 300–350 | ▰▰▰▰▱ | ▰▰▰▱▱ | Clash-free model, specifications, tender package | [Code compliance](#permitting-codes--compliance), [Documents](#documents-drawings--knowledge), [Take-off](#estimating--quantity-take-off) |
| 5 Manufacturing & Construction | LOD 400 (fabrication) | ▰▰▰▰▰ | ▰▰▰▰▱ | Fabrication models, 4D/5D, site records | [Scheduling](#planning-scheduling--cost), [Progress](#site-progress--quality-monitoring), [Safety](#health-safety--computer-vision), [Robotics](#physical-ai) |
| 6 Handover | LOD 500 (verified as-built) | ▰▰▰▰▱ | ▰▰▰▰▰ | As-built model, [COBie](https://www.wbdg.org/bim/cobie), O&M manuals | [Scan-to-BIM](#scan-to-bim--3d-understanding), [Reality capture](#reality-capture--neural-reconstruction) |
| 7 Use | Asset Information Model | ▰▰▰▱▱ *(but lasts decades)* | ▰▰▰▰▰ | AIM, digital twin, maintenance history | [Building operations & asset intelligence](#building-operations--asset-intelligence), [Ontologies](#semantic--building-ontologies) |

<sub>*Level of Development (LOD) follows the US [BIMForum](https://bimforum.org) convention. ISO 19650 and the UK use "Level of Information Need" (ISO 7817-1) instead. Bars are qualitative.</sub>

**The two big insights for AI:**
1. **The decision–information paradox.** The early stages have the most influence over cost, carbon and performance, but the least information. AI that brings late-stage knowledge forward (cost, buildability, energy, compliance) into concept design has outsized value.
2. **The handover cliff.** Rich design and construction data is often lost when the asset passes to operations. Spatial AI (scan-to-BIM) and agents that read O&M documents can rebuild what was lost. Openly structured data (IFC, COBie, Brick) stops it being lost in the first place.

**Further reading:** [What is BIM? (NBS)](https://www.thenbs.com/knowledge/what-is-building-information-modelling-bim) · [UK BIM Framework](https://www.ukbimframework.org) · [buildingSMART openBIM](https://www.buildingsmart.org)

</details>

---

## Contents

- [BIM Primer](#bim-primer-from-client-brief-to-building-operations--asset-intelligence)
- [Foundations](#foundations)
  - [Learning Resources](#learning-resources)
  - [Books](#books)
  - [Related Awesome Lists](#related-awesome-lists)
- [Data & Interoperability](#data--interoperability)
  - [openBIM & Open Standards](#openbim--open-standards)
  - [Open-Source BIM Toolkits](#open-source-bim-toolkits)
  - [AEC Data Platforms & APIs](#aec-data-platforms--apis)
  - [Semantic & Building Ontologies](#semantic--building-ontologies)
  - [Computational Design Environments](#computational-design-environments)
  - [Rhino & Grasshopper Plugins and Workflows](#rhino--grasshopper-plugins-and-workflows)
- [AI Paradigms](#ai-paradigms)
  - [Agentic AI](#agentic-ai)
    - [MCP Servers for AEC Tools](#mcp-servers-for-aec-tools)
    - [Vendor Copilots & Assistants](#vendor-copilots--assistants)
    - [Agent Frameworks](#agent-frameworks)
    - [Agent Observability & Evaluation](#agent-observability--evaluation)
    - [Agentic AEC Research](#agentic-aec-research)
  - [Spatial AI](#spatial-ai)
    - [Reality Capture & Neural Reconstruction](#reality-capture--neural-reconstruction)
    - [Scan-to-BIM & 3D Understanding](#scan-to-bim--3d-understanding)
    - [Spatial Foundation Models & Scene Graphs](#spatial-foundation-models--scene-graphs)
    - [Drawing & Floor Plan Understanding](#drawing--floor-plan-understanding)
    - [Geospatial & City Scale](#geospatial--city-scale)
  - [Physical AI](#physical-ai)
    - [On-Site Construction Robotics](#on-site-construction-robotics)
    - [Autonomous Heavy Equipment](#autonomous-heavy-equipment)
    - [Drones & Legged Inspection](#drones--legged-inspection)
    - [Robotic Fabrication & Digital Construction](#robotic-fabrication--digital-construction)
    - [Simulation, World Models & Robot Learning](#simulation-world-models--robot-learning)
- [Lifecycle Applications](#lifecycle-applications)
  - [Site, Feasibility & Massing](#site-feasibility--massing)
  - [Generative & Computational Design](#generative--computational-design)
  - [AI Visualisation & Rendering](#ai-visualisation--rendering)
  - [Engineering Analysis & Simulation](#engineering-analysis--simulation)
  - [Permitting, Codes & Compliance](#permitting-codes--compliance)
  - [Documents, Drawings & Knowledge](#documents-drawings--knowledge)
  - [Estimating & Quantity Take-off](#estimating--quantity-take-off)
  - [Planning, Scheduling & Cost](#planning-scheduling--cost)
  - [Site Progress & Quality Monitoring](#site-progress--quality-monitoring)
  - [Health, Safety & Computer Vision](#health-safety--computer-vision)
  - [Building Operations & Asset Intelligence](#building-operations--asset-intelligence)
- [Datasets & Benchmarks](#datasets--benchmarks)
- [Research Papers & Surveys](#research-papers--surveys)
- [Trust & Governance](#trust--governance)
- [Communities, Events & Media](#communities-events--media)
- [Contributing](#contributing)
- [License](#license)

---

## Foundations

### Learning Resources

- 🎓 [Hugging Face Agents Course](https://huggingface.co/learn/agents-course) - Free course on building and evaluating AI agents. Covers the concepts behind agentic workflows for AEC.
- 🎓 [Practical Deep Learning for Coders (fast.ai)](https://course.fast.ai) - Hands-on, code-first deep learning course. A good on-ramp for engineers who already know Python.
- 🎓 [Parametric Camp](https://www.youtube.com/@ParametricCamp) - Video tutorials on computational design, Grasshopper and coding for architects.
- 🎓 [Gediminas Kirdeikis](https://www.youtube.com/c/GediminasKirdeikis/videos) - YouTube channel by an architect and educator covering architecture, design technology and practice.
- 🎓 [DigitalFUTURES](https://www.digitalfutures.world) - Free global workshops and talks on computational design, AI and robotics in architecture.
- 🎓 [PAACADEMY](https://paacademy.com/) - Parametric Architecture's online courses and live workshops on Grasshopper, Rhino, Blender, computational design and AI in architecture.
- 🎓 [Model Context Protocol docs](https://modelcontextprotocol.io) - The open protocol behind most AEC tool-using agents. Start here before building an MCP server for Revit, Rhino or IFC.
- 🎓 [LeRobot](https://github.com/huggingface/lerobot) - Hugging Face's open library and tutorials for real-world robot learning. A practical entry point to Physical AI.
- 🎓 [ArchiGAN: a Generative Stack for Apartment Building Design](https://developer.nvidia.com/blog/archigan-generative-stack-apartment-building-design/) - A widely cited early demonstration of GANs applied to floor plan generation, by Stanislas Chaillou.

### Books

- 🎓 [Data-Driven Construction](https://datadrivenconstruction.io) - Artem Boiko's guide to data, automation and analytics in construction, with free open-access chapters.
- 🎓 [Architectural Intelligence: How Designers and Architects Created the Digital Landscape](https://mitpress.mit.edu/9780262537001/architectural-intelligence/) - Molly Wright Steenson (MIT Press). The history of AI and architecture, told through Alexander, Negroponte, Price and others.

### Related Awesome Lists

- 🎓 [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) - General MCP server directory. Useful for wiring AEC agents to non-AEC tools.
- 🎓 [awesome-3D-gaussian-splatting](https://github.com/MrNeRF/awesome-3D-gaussian-splatting) - Comprehensive Gaussian splatting papers and code.
- 🎓 [awesome-point-cloud-analysis](https://github.com/Yochengliu/awesome-point-cloud-analysis) - Point cloud deep learning papers and datasets.
- 🎓 [awesome-robotics](https://github.com/kiloreux/awesome-robotics) - General robotics resources.

---

## Data & Interoperability

> AI is only as good as the data it can see. Clean, open, semantically rich building data is the precondition for every paradigm below.

### openBIM & Open Standards

- [IFC (Industry Foundation Classes)](https://technical.buildingsmart.org/standards/ifc/) - The ISO 16739 open schema for building and infrastructure data. It is the lingua franca for AI that reads BIM.
- 🟢 [IDS (Information Delivery Specification)](https://github.com/buildingSMART/IDS) - Machine-readable information requirements. Use it to check whether AI-generated or AI-edited models meet the brief.
- 🟢 [BCF (BIM Collaboration Format)](https://github.com/buildingSMART/BCF-XML) - Open format for issues and clashes. Agents can use it to raise traceable findings.
- [ISO 19650](https://www.iso.org/standard/68078.html) - The international framework for information management using BIM.
- 🟢 [OpenUSD](https://openusd.org) - Universal Scene Description. Increasingly the bridge between BIM, simulation and Physical AI (for example, NVIDIA Omniverse).
- [buildingSMART International](https://www.buildingsmart.org) - Standards body for openBIM.

### Open-Source BIM Toolkits

- 🟢 [IfcOpenShell](https://github.com/IfcOpenShell/IfcOpenShell) - Python/C++ library for reading, writing and analysing IFC. The backbone of most open AI-for-BIM pipelines.
- 🟢 [Bonsai](https://bonsaibim.org) - Native IFC authoring inside Blender (formerly BlenderBIM). Many IFC MCP servers target it.
- 🟢 [That Open Engine](https://github.com/ThatOpen/engine_components) - Web-based BIM toolkit (formerly IFC.js) for building browser apps on IFC.
- 🟢 [web-ifc](https://github.com/ThatOpen/engine_web-ifc) - High-speed IFC parsing in the browser via WebAssembly.
- 🟢 [xBIM Toolkit](https://github.com/xBimTeam) - .NET libraries for IFC.
- 🟢 [ezdxf](https://github.com/mozman/ezdxf) - Python library for reading and writing DXF drawings. Useful for 2D drawing AI pipelines.

### AEC Data Platforms & APIs

- 🟢 [Speckle](https://speckle.systems) - Open-source data hub that connects Revit, Rhino, Grasshopper, Blender, Power BI and more. A natural data layer for AI ([server](https://github.com/specklesystems/speckle-server), [specklepy](https://github.com/specklesystems/specklepy), [.NET connectors](https://github.com/specklesystems/speckle-sharp-connectors)).
- 💼 [Autodesk Platform Services](https://aps.autodesk.com) - Cloud APIs for Autodesk data, including the AEC Data Model, Model Derivative and Automation APIs.
- 🟢 [Rhino.Compute](https://github.com/mcneel/compute.rhino3d) - Runs Rhino and Grasshopper geometry headlessly as a service. Useful for AI pipelines that need real geometry kernels.
- 🟢 [rhino3dm](https://github.com/mcneel/rhino3dm) - Open-source libraries based on openNURBS for reading and writing Rhino .3dm files from Python, JavaScript and .NET without Rhino.
- 🟢 [Hypar Elements](https://github.com/hypar-io/Elements) - Code-first building element library behind the [Hypar](https://hypar.io) platform.
- 💼 [BIMobject](https://www.bimobject.com/en) - Marketplace of manufacturer BIM objects for Revit, Archicad, SketchUp and other tools, with product data attached.
- 💼 [3D Warehouse](https://3dwarehouse.sketchup.com/) - Trimble's free online library of SketchUp models, including manufacturer products, with uploads converted to USD and GLB.
- [Open Source Construction](https://opensource.construction) - Directory and community for open-source projects in construction.

### Semantic & Building Ontologies

- 🟢 [Brick Schema](https://brickschema.org) - Ontology for building systems and sensors. Grounds AI agents in operational building data.
- 🟢 [Project Haystack](https://project-haystack.org) - Semantic tagging standard for building equipment and IoT data.
- 🟢 [RealEstateCore](https://www.realestatecore.io) - Ontology for real estate and smart buildings, used with Azure Digital Twins.
- 🟢 [Topologic](https://topologic.app) - Non-manifold topology for spatial reasoning and graph ML on buildings ([topologicpy](https://github.com/wassimj/topologicpy)).

### Computational Design Environments

- 💼 [Grasshopper](https://www.grasshopper3d.com) - Visual programming for Rhino. Home to many AI and optimisation plug-ins.
- 🟢 [Dynamo](https://dynamobim.org) - Visual programming for Revit and other Autodesk tools.
- 🟢 [pyRevit](https://github.com/pyrevitlabs/pyRevit) - Rapid Python add-in development for Revit. A common way to host AI scripts.
- 🟢 [Rhino.Inside.Revit](https://github.com/mcneel/rhino.inside-revit) - Runs Rhino and Grasshopper inside Revit.
- 🟢 [COMPAS](https://compas.dev) - Open-source Python framework for computational research in AEC, from ETH Zurich ([GitHub](https://github.com/compas-dev/compas)).

### Rhino & Grasshopper Plugins and Workflows

- 💼 [ArchiHacks](https://plugin.archihacks.com/) - Rhino and Revit plug-in that generates AI visualisations from the Rhino viewport.
- 💼 [BEAM (MKS DTECH)](https://www.mksdtech.com/products/beam) - Rhino-to-Revit bridge that adds BIM data to Rhino geometry and exports it to Revit or IFC, with a free LITE tier.
- 🟢 [Bowerbird](https://github.com/oberbichler/Bowerbird) - Open-source digital fabrication and computational geometry plug-in for Rhino and Grasshopper.
- 💼 [Cityweft](https://www.cityweft.com/) - 3D site context platform with a Rhino and Grasshopper plug-in that imports buildings and terrain for a chosen location.
- 🟢 [LoopFlow](https://github.com/ChihyuTsai-Oli/LoopFlow) - Open-source Rhino plug-in that semi-automatically keeps 2D drawings and the 3D model in sync, from schematic design to construction documents.
- 💼 [Raven](https://www.raven.build/en) - AI assistant inside Rhino that builds and edits live Grasshopper definitions, showing each change for review before it is kept.
- 💼 [Rhino Nature](https://rhinonature.com/) - Non-destructive scattering plug-in for Rhino that places large numbers of plants, rocks and other objects in a scene.
- 💼 [Treform](https://treform.ai/) - AI modelling agent that runs beside Rhino and generates editable massing, plans and sections from text or reference images.

---

## AI Paradigms

### Agentic AI

> **What it is:** LLM-driven systems that plan, call tools and take multi-step actions. Examples include querying a model, editing a Revit family, checking a clause or drafting an RFI response.
> **Why it matters in AEC:** most delivery effort happens inside software and documents. Agents can work there directly, but they need guardrails, audit trails and human sign-off.

#### MCP Servers for AEC Tools

- 💼 [Autodesk Revit Public MCP Server](https://www.autodesk.com/blogs/aec/2026/06/17/revit-public-mcp-server/) - Autodesk's official, supported MCP server for Revit 2027. It works with any MCP-compatible LLM client.
- 🎓 [Revit Gen AI: MCP, RAG and Vibe](https://blog.autodesk.io/revit-gen-ai-mcp-rag-and-vibe/) - Autodesk developer blog on community Revit MCP experiments.
- 🟢 [mcp-servers-for-revit](https://github.com/mcp-servers-for-revit) - Community framework that pairs a Node.js MCP server with a C# Revit add-in over WebSockets (Revit 2020–2026).
- 🟢 [revit-mcp](https://github.com/revit-mcp) - Original community Revit MCP server and plug-in.
- 🟢 [BlenderMCP](https://github.com/ahujasid/blender-mcp) - Connects Blender to LLMs through MCP for prompt-driven 3D modelling.
- 🟢 [Bonsai_mcp](https://github.com/JotaDeRodriguez/Bonsai_mcp) - BlenderMCP fork with IFC support through Bonsai and IfcOpenShell.
- 🟢 [ifc-bonsai-mcp / MCP4IFC](https://github.com/Show2Instruct/ifc-bonsai-mcp) - MCP server that lets LLMs read, create and edit IFC models in Bonsai ([project page](https://show2instruct.github.io/mcp4ifc/), 📄 [paper](https://arxiv.org/abs/2511.05533)).
- 🟢 [RhinoMCP](https://github.com/jingcheng-chen/rhinomcp) - Lets LLMs model geometry, read documents and build Grasshopper definitions in Rhino.
- 🟢 [rhino-grasshopper-mcp](https://github.com/dongwoosuk/rhino-grasshopper-mcp) - Grasshopper-focused MCP server with live connection to running Rhino instances.
- 🟢 [speckle-mcp](https://github.com/bimgeek/speckle-mcp) - MCP server for querying Speckle projects and model data.

> ⚠️ Community MCP servers often expose arbitrary code execution inside your authoring tool. Run them in sandboxed environments, on copies of production models, and review every change before it is committed.

#### Vendor Copilots & Assistants

- 🎓 [Autodesk Assistant & neural CAD (AU 2025)](https://aecmag.com/ai/autodesk-shows-its-ai-hand/) - AEC Magazine on Autodesk's agentic assistant, first piloted in Revit, and its neural CAD foundation models for Forma.
- 💼 [Bentley Infrastructure AI](https://www.bentley.com/news/bentley-systems-advances-infrastructure-ai-with-new-applications-and-industry-collaboration/) - Bentley Copilot, an AI drawing-annotation agent for OpenRoads/OpenRail, and the Infrastructure AI Co-Innovation Initiative.
- 💼 [ArchiLabs](https://archilabs.ai) - AI copilot that automates repetitive Revit tasks from natural language.
- 💼 [Nomic](https://www.nomic.ai) - AI agents for engineering and construction document sets.
- 💼 [Trunk Tools](https://trunktools.com) - AI agents that answer questions and automate workflows across construction project documents.
- 💼 [Augmenta](https://www.augmenta.ai) - Generative and agentic AI for automated building systems design (electrical, MEP).

#### Agent Frameworks

- 🟢 [LangGraph](https://github.com/langchain-ai/langgraph) - Stateful, graph-based orchestration for multi-agent workflows.
- 🟢 [Claude Agent SDK](https://github.com/anthropics/claude-agent-sdk-python) - Python SDK for building tool-using agents with MCP support.
- 🟢 [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) - Lightweight framework for multi-agent workflows with handoffs and guardrails.
- 🟢 [AutoGen](https://github.com/microsoft/autogen) - Microsoft's framework for multi-agent conversation and collaboration.
- 🟢 [smolagents](https://github.com/huggingface/smolagents) - Minimal code-acting agents from Hugging Face.

#### Agent Observability & Evaluation

> In regulated work, an agent action without a trace is an action you cannot defend. Log every prompt, tool call and model change.

- 🟢 [Langfuse](https://langfuse.com) - Open-source tracing, evaluation and prompt management for LLM applications.
- 🟢 [Arize Phoenix](https://github.com/Arize-ai/phoenix) - Open-source LLM tracing and evaluation built on OpenTelemetry.
- 🟢 [Inspect AI](https://inspect.aisi.org.uk) - UK AI Security Institute's framework for rigorous LLM and agent evaluations.
- 🟢📊 [AEC-Bench](https://github.com/nomic-ai/aec-bench) - Multimodal benchmark for agents working on real construction drawings and project documents (📄 [paper](https://arxiv.org/abs/2603.29199)).

#### Agentic AEC Research

- 📄 [Text2BIM: Generating Building Models Using an LLM-based Multi-Agent Framework](https://arxiv.org/abs/2408.08054) - Product owner, architect, programmer and reviewer agents produce editable BIM in Vectorworks, with a rule-based checker in the loop.
- 📄 [A Reference Architecture for MCP Servers in Agentic BIM](https://arxiv.org/abs/2601.00809) - Modular, API-agnostic design for reproducible agent–BIM interaction, plus a survey of existing BIM MCP servers.

### Spatial AI

> **What it is:** AI that perceives, reconstructs and reasons about 3D space. It turns pixels and points into walls, rooms, elements and relationships.
> **Why it matters in AEC:** it closes the gap between *as-designed* and *as-built*. That gap is where most cost, risk and rework sits.

#### Reality Capture & Neural Reconstruction

- 🟢 [3D Gaussian Splatting](https://github.com/graphdeco-inria/gaussian-splatting) - Reference implementation of real-time radiance field rendering (📄 [paper](https://arxiv.org/abs/2308.04079)).
- 🟢 [Nerfstudio](https://github.com/nerfstudio-project/nerfstudio) - Modular framework for NeRFs and splats.
- 🟢 [gsplat](https://github.com/nerfstudio-project/gsplat) - Fast, CUDA-accelerated Gaussian splatting library.
- 🟢 [COLMAP](https://colmap.github.io) - Structure-from-Motion and Multi-View Stereo. The standard first step in photogrammetry.
- 🟢 [OpenDroneMap](https://www.opendronemap.org) - Open-source drone photogrammetry: orthophotos, point clouds and meshes.
- 🎓 [Introducing Gaussian Splats for AEC](https://aecmag.com/reality-capture-modelling/introducing-gaussian-splats-for-aec/) - AEC Magazine primer on splats for site documentation and AI training.
- 💼 [NavVis](https://www.navvis.com) - Mobile mapping systems for large indoor and outdoor reality capture.
- 💼 [Matterport](https://matterport.com) - Digital twin capture for existing buildings.
- 💼 [Polycam](https://poly.cam) - Mobile LiDAR, photogrammetry and splat capture.
- 💼 [Apple RoomPlan](https://developer.apple.com/augmented-reality/roomplan/) - On-device LiDAR room scanning API that outputs parametric room layouts.

#### Scan-to-BIM & 3D Understanding

- 🟢📄 [Cloud2BIM](https://arxiv.org/abs/2503.11498) - Open-source pipeline that converts large point clouds into IFC.
- 🟢 [Scan-to-BIM (CVPR 2024)](https://github.com/Saiga1105/Scan-to-BIM-CVPR-2024) - Deep-learning parametric IFC reconstruction of walls, floors, ceilings and doors.
- 🟢 [pystruct3d](https://github.com/humantecheu/pystruct3d) - Hybrid segmentation and geometric reconstruction pipeline to IFC (BIMStruct3D).
- 🟢 [Pointcept](https://github.com/Pointcept/Pointcept) - Codebase for point cloud perception, including Point Transformer V3 (📄 [paper](https://arxiv.org/abs/2312.10035)).
- 🟢 [Open3D](https://www.open3d.org) - Library for 3D data processing.
- 🟢 [CloudCompare](https://www.cloudcompare.org) - Point cloud and mesh processing and comparison.
- 🟢 [PDAL](https://pdal.io) - Point Data Abstraction Library for LiDAR pipelines.
- 🟢 [Segment Anything 2](https://github.com/facebookresearch/sam2) - Promptable segmentation for images and video. Widely used to label site imagery.

#### Spatial Foundation Models & Scene Graphs

- 🟢 [SpatialLM](https://github.com/manycore-research/SpatialLM) - LLM that turns 3D point clouds into structured layouts (walls, doors, windows, oriented object boxes).
- 📄 [SceneScript](https://www.projectaria.com/scenescript/) - Meta's research on reconstructing scenes as structured language commands for architectural layouts.
- 🟢 [Hydra](https://github.com/MIT-SPARK/Hydra) - Real-time 3D scene graph construction from MIT SPARK Lab.
- 📄 [ConceptGraphs](https://concept-graphs.github.io) - Open-vocabulary 3D scene graphs for perception and planning.
- 💼 [World Labs](https://www.worldlabs.ai) - Large world models that generate and reason about 3D environments.
- 💼 [World Labs Atlas](https://worldlabs.ai/atlas) - World model that generates, reconstructs and simulates 3D environments from a few photos, with point-cloud and Gaussian-splat outputs.
- 💼 [Niantic Spatial](https://www.nianticspatial.com) - Geospatial models and large-scale reconstruction for geolocated spatial AI.

#### Drawing & Floor Plan Understanding

- 🟢📊 [CubiCasa5K](https://github.com/CubiCasa/CubiCasa5k) - 5,000 floor plans with 80+ object categories, plus a multi-task baseline model.
- 📊 [FloorPlanCAD](https://floorplancad.github.io) - 16,000+ vector CAD floor plans annotated for panoptic symbol spotting.
- 📊📄 [ArchCAD-400K](https://arxiv.org/abs/2503.22346) - Large-scale architectural CAD drawing dataset with a symbol-spotting baseline.
- 🟢 [Docling](https://github.com/docling-project/docling) - Converts PDFs (including specifications and reports) into structured data for LLM pipelines.
- 🟢 [Unstructured](https://github.com/Unstructured-IO/unstructured) - Document parsing and chunking for retrieval-augmented generation.

#### Geospatial & City Scale

- 🟢📊 [Overture Maps](https://overturemaps.org) - Open global map data, including buildings, places and transportation.
- 📊 [Google Open Buildings](https://sites.research.google/open-buildings/) - AI-derived building footprints across Africa, Asia and Latin America.
- 🟢📊 [Microsoft Global ML Building Footprints](https://github.com/microsoft/GlobalMLBuildingFootprints) - 1.4B+ building footprints detected from imagery.
- 🟢💼 [Cesium](https://cesium.com) - 3D Tiles and geospatial platform for city-scale digital twins.

### Physical AI

> **What it is:** AI that senses and acts in the physical world. This covers robots, autonomous machines, drones and the foundation models and simulators that train them.
> **Why it matters in AEC:** labour shortages, safety and productivity. Construction sites are the hardest environment robots face: unstructured, changing, outdoors and shared with people.

#### On-Site Construction Robotics

- 💼 [Dusty Robotics](https://www.dustyrobotics.com) - BIM-driven layout robots that print floor layouts directly onto slabs.
- 💼 [Rugged Robotics](https://www.ruggedrobotics.com) - Robotic layout-as-a-service.
- 💼 [Civ Robotics](https://www.civrobotics.com) - Autonomous surveying and staking robots for solar and civil sites.
- 💼 [Canvas](https://www.canvas.build) - Drywall finishing robot.
- 💼 [Okibo](https://okibo.com) - Autonomous plastering and painting robots.
- 💼 [Advanced Construction Robotics](https://www.advancedconstructionrobotics.com) - TyBot and IronBot rebar-tying and placing robots for bridge decks.
- 💼 [Construction Robotics](https://www.construction-robotics.com) - SAM masonry robot and MULE material lift assist.
- 💼 [Monumental](https://www.monumental.co) - Autonomous bricklaying robots.
- 💼 [FBR (Hadrian X)](https://www.fbr.com.au) - Large-scale outdoor bricklaying robot.
- 💼 [Kewazo](https://www.kewazo.com) - Robotic scaffolding logistics and site data.
- 🎓 [50 Companies Delivering Robotics in Construction](https://www.bdcnetwork.com/aec-tech/article/55394058/50-companies-delivering-robotics-in-construction) - Building Design + Construction market map.

#### Autonomous Heavy Equipment

- 💼 [Built Robotics](https://www.builtrobotics.com) - Autonomous piling and trenching systems, used heavily on solar farms.
- 💼 [Bedrock Robotics](https://bedrockrobotics.com) - Retrofit autonomy for excavators and earthmoving fleets.
- 💼 [Gravis Robotics](https://gravisrobotics.com) - ETH Zurich spin-out that turns heavy machinery into autonomous robots.

#### Drones & Legged Inspection

- 💼 [Boston Dynamics Spot](https://bostondynamics.com/products/spot/) - Legged robot for autonomous site walks, reality capture and inspection.
- 💼 [Skydio](https://www.skydio.com) - Autonomous drones for infrastructure inspection and site capture.
- 💼 [DroneDeploy](https://www.dronedeploy.com) - Drone and ground reality capture with AI progress analytics.

#### Robotic Fabrication & Digital Construction

- 🟢 [COMPAS FAB](https://github.com/compas-dev/compas_fab) - Robotic fabrication planning and control for architecture (ROS, MoveIt).
- 💼 [Robots in Architecture (KUKA|prc)](https://robotsinarchitecture.org) - Parametric robot control for Grasshopper and associated research community.
- 💼 [ICON](https://www.iconbuild.com) - Large-scale 3D printing of buildings.
- 💼 [COBOD](https://cobod.com) - Construction 3D printers.
- [NCCR Digital Fabrication](https://dfab.ch) - Swiss research programme on robotics and digital fabrication in architecture.
- [Gramazio Kohler Research](https://gramaziokohler.arch.ethz.ch) - ETH Zurich pioneers of robotic architecture.
- [ICD University of Stuttgart](https://www.icd.uni-stuttgart.de) - Institute for Computational Design and Construction.

#### Simulation, World Models & Robot Learning

- 💼 [NVIDIA Omniverse](https://www.nvidia.com/en-us/omniverse/) - OpenUSD-based platform for physically accurate digital twins and robot simulation.
- 🟢 [NVIDIA Cosmos](https://www.nvidia.com/en-us/ai/cosmos/) - World foundation models for generating synthetic training data for physical AI ([GitHub](https://github.com/nvidia-cosmos)).
- 🟢 [Isaac Sim](https://developer.nvidia.com/isaac/sim) / [Isaac Lab](https://github.com/isaac-sim/IsaacLab) - Robot simulation and reinforcement learning.
- 🟢 [MuJoCo](https://mujoco.org) - Physics engine for robotics research.
- 🟢 [ROS 2](https://docs.ros.org) - Robot Operating System, the middleware behind most research construction robots.
- 🟢📊 [Open X-Embodiment](https://robotics-transformer-x.github.io) - Cross-robot dataset and RT-X models (📄 [paper](https://arxiv.org/abs/2310.08864)).
- 🟢 [OpenVLA](https://openvla.github.io) - Open vision-language-action model for robot manipulation.
- 🟢 [openpi](https://github.com/Physical-Intelligence/openpi) - Physical Intelligence's open-source π0 VLA models.

---

## Lifecycle Applications

### Site, Feasibility & Massing

- 💼 [Autodesk Forma](https://www.autodesk.com/products/forma/overview) - Cloud early-stage planning with AI-powered wind, daylight, noise and microclimate analysis.
- 💼 [TestFit](https://www.testfit.io) - Real-time site and building configurator for feasibility studies.
- 💼 [Archistar](https://www.archistar.ai) - Property site analysis, generative feasibility and AI e-permitting.
- 💼 [Arcol](https://www.arcol.io) - Collaborative browser-based early-stage BIM.

### Generative & Computational Design

- 💼 [Finch3D](https://www.finch3d.com) - Graph-based generative floor plan design.
- 💼 [Higharc](https://www.higharc.com) - Generative design and automation platform for homebuilders.
- 💼 [Snaptrude](https://www.snaptrude.com) - Browser-based BIM with AI-assisted design.
- 💼 [Maket](https://www.maket.ai) - Generative residential floor plans from requirements.
- 💼 [3DRoomDesign.ai](https://3droomdesign.ai/) - AI-assisted residential floor plan creation and conversion of plan images into editable 3D room layouts for early-stage design exploration.
- 💼 [Zoo Design Studio](https://zoo.dev/design-studio) - CAD application with a built-in conversational agent (Zookeeper) that generates and edits geometry from text prompts and code.
- [Wallacei](https://www.wallacei.com) - Evolutionary multi-objective optimisation for Grasshopper.
- 🟢📄 [House-GAN++](https://github.com/ennauata/houseganpp) - Graph-constrained generative floor plan layouts.
- 🟢📄 [HouseDiffusion](https://github.com/aminshabani/house_diffusion) - Diffusion-based vector floor plan generation (📄 [paper](https://arxiv.org/abs/2211.13287)).
- 🟢📄 [Graph2Plan](https://github.com/HanHan55/Graph2plan) - Floor plan generation from layout graphs (📄 [paper](https://arxiv.org/abs/2004.13204)).
- 🟢 [text-to-cad](https://github.com/earthtojake/text-to-cad) - Agent skills and plugins that let coding agents generate, check and export parametric 3D CAD models (STEP, STL, 3MF, GLB) from Python scripts.

### AI Visualisation & Rendering

- 💼 [Veras (EvolveLAB)](https://www.evolvelab.io/veras) - AI rendering plug-in for Revit, Rhino, SketchUp and Forma.
- 💼 [LookX](https://www.lookx.ai) - Generative AI rendering trained for architecture.
- 💼 [ArchitecturesAI](https://architecturesai.com/) - Browser tool that turns prompts, sketches, floor plans or photos into architectural renders, with a free tier.
- 💼 [ArchMaster AI](https://archmasterai.com/) - AI visualisation tool that turns sketches, CAD drawings and concepts into photorealistic architectural and interior renders.
- 💼 [RunDiffusion](https://www.rundiffusion.com/) - Hosted cloud GPUs for running ComfyUI and other Stable Diffusion interfaces without a local setup.
- 🟢 [ComfyUI](https://github.com/comfyanonymous/ComfyUI) - Node-based diffusion workflow engine popular for controlled architectural visualisation.
- 🟢 [ControlNet](https://github.com/lllyasviel/ControlNet) - Conditions diffusion models on edges, depth or line drawings to keep design intent intact.

### Engineering Analysis & Simulation

- 🟢 [Ladybug Tools](https://www.ladybug.tools) - Environmental, daylight and energy analysis for Grasshopper and Python ([GitHub](https://github.com/ladybug-tools)).
- 🟢 [EnergyPlus](https://energyplus.net) / [OpenStudio](https://openstudio.net) - US DOE whole-building energy simulation. A common source of training data for ML surrogates.
- 🟢 [OpenSeesPy](https://github.com/zhuminjie/OpenSeesPy) - Python interface to [OpenSees](https://opensees.berkeley.edu) for structural and earthquake engineering.
- 💼 [Karamba3D](https://www.karamba3d.com) - Parametric structural analysis in Grasshopper.
- 🟢 [NVIDIA PhysicsNeMo](https://github.com/NVIDIA/physicsnemo) - Physics-ML framework (formerly Modulus) for building fast simulation surrogates.
- 🟢 [DeepXDE](https://github.com/lululxvi/deepxde) - Physics-informed neural networks library.
- 🟢 [neuraloperator](https://github.com/neuraloperator/neuraloperator) - Fourier and other neural operators for learning PDE solutions.
- 💼 [Ansys SimAI](https://www.ansys.com/products/simai) - AI simulation surrogates trained on prior simulation results.
- 💼 [PhysicsX](https://www.physicsx.ai) - AI engineering platform for simulation-driven design.
- 💼 [Orbital Stack](https://www.orbitalstack.com) - AI-accelerated wind and microclimate analysis.
- 💼 [cove.tool](https://cove.tool) - Building performance analysis and AI-assisted energy modelling.

### Permitting, Codes & Compliance

- 💼 [UpCodes](https://up.codes) - Searchable building codes with an AI code assistant.
- 💼 [PermitFlow](https://www.permitflow.com) - AI-assisted construction permitting.
- 📄 [Using LLMs for the Interpretation of Building Regulations](https://arxiv.org/abs/2407.21060) - GPT models translating regulations into LegalRuleML.
- 📄 [LLM-Driven Code Compliance Checking in BIM](https://arxiv.org/abs/2506.20551) - Converts regulations into executable Python checks that run in Revit.
- 💼 [CivCheck](https://www.civcheck.ai) - AI-assisted plan review that pre-screens permit applications for completeness and code compliance, with staff approving every finding.
- 💼 [Symbium](https://symbium.com) - Automated building, zoning and energy code checks for residential permitting, integrated with jurisdictions' permit tracking systems.
- 📄 [Automatic Rule-Based Checking of Building Designs](https://doi.org/10.1016/j.autcon.2009.07.002) - Eastman et al., *Automation in Construction*, 2009. The reference architecture for BIM rule checking (interpret, prepare, execute, report) that LLM-based checkers build on.

### Documents, Drawings & Knowledge

- 💼 [Document Crunch](https://www.documentcrunch.com) - AI contract and specification review for construction risk.
- 💼 [Civils.ai](https://civils.ai) - AI for civil and construction document analysis.
- 💼 [Swapp](https://www.swapp.ai) - AI-generated construction document sets.
- 💼 [Autodesk AutoSpecs](https://construction.autodesk.com/tools/autospecs-construction-submittal-log/) - Generates draft submittal logs from specification books and highlights changes between spec revisions.

### Estimating & Quantity Take-off

- 💼 [Togal.AI](https://www.togal.ai) - AI-automated take-off from drawings.
- 💼 [Kreo](https://www.kreo.net) - Browser-based 2D take-off and estimating with AI auto-measure, auto-count and an approval-gated agent.
- 💼 [Beam AI](https://www.ibeam.ai) - AI take-off from PDF plan sets and specifications, with human quality review before delivery.
- 💼 [Dooza Takeoff](https://www.dooza.ai/takeoff) - AI-assisted quantity take-off from PDF plans with human estimator QA, 10-hour turnaround, and a free browser-based PDF takeoff tool (US CSI, AU ANZSMM, UK NRM2).
- 🛠️ [Construction BOQ & Takeoff Templates](https://github.com/sibi-narendran/construction-boq-takeoff-templates) - MIT-licensed Excel Bill of Quantities and quantity take-off templates for US CSI MasterFormat, AU ANZSMM, and UK NRM2 with worked drywall and roofing examples.

### Planning, Scheduling & Cost

- 💼 [ALICE Technologies](https://www.alicetechnologies.com) - Generative construction scheduling and scenario simulation.
- 💼 [nPlan](https://www.nplan.io) - Schedule risk forecasting trained on hundreds of thousands of past projects.
- 💼 [Procore](https://www.procore.com) - Construction management platform with embedded AI agents.

### Site Progress & Quality Monitoring

- 💼 [OpenSpace](https://www.openspace.ai) - 360° reality capture with AI progress tracking.
- 💼 [Buildots](https://buildots.com) - Helmet-camera capture compared against BIM to track progress.
- 💼 [Doxel](https://www.doxel.ai) - AI progress tracking and earned-value analytics.
- 💼 [Disperse](https://www.disperse.io) - AI-assisted site progress analytics.
- 💼 [Reconstruct](https://www.reconstructinc.com) - Reality–BIM–schedule comparison for progress and quality.

### Health, Safety & Computer Vision

- 💼 [viAct](https://www.viact.ai) - Computer-vision safety monitoring for construction sites.
- 📄📊 [SODA: Site Object Detection Dataset](https://arxiv.org/abs/2202.09554) - Around 20,000 site images with 15 classes covering workers, materials, machines and layout.
- 📄📊 [VCVW-3D](https://arxiv.org/abs/2305.17927) - Synthetic construction vehicles and workers dataset with 3D annotations.

### Building Operations & Asset Intelligence

> Traditionally called *facilities management (FM)*. This covers running, maintaining and adapting buildings over their decades of use, and turning operational data (sensors, maintenance records, the Asset Information Model, digital twins) into intelligence about the asset.

- 🟢 [BOPTEST](https://ibpsa.github.io/project1-boptest/) - Benchmarking framework for building control algorithms, including reinforcement learning.
- 🟢 [CityLearn](https://github.com/intelligent-environments-lab/CityLearn) - Reinforcement-learning environment for grid-interactive building energy management.
- 🟢 [Sinergym](https://github.com/ugr-sail/sinergym) - Gymnasium environments wrapping EnergyPlus for building control.
- 🟢📊 [BuildingsBench](https://github.com/NREL/BuildingsBench) - NREL benchmark and models for building energy load forecasting.

---

## Datasets & Benchmarks

| Domain | Resource | Description |
|---|---|---|
| LLM knowledge | [AECBench](https://github.com/ArchiAI-LAB/AECBench) | 📊 4,800 Chinese-language questions across 23 AEC tasks and 5 cognitive levels (📄 [paper](https://arxiv.org/abs/2509.18776)). |
| Agentic | [AEC-Bench](https://github.com/nomic-ai/aec-bench) | 📊 Multimodal agent tasks on real construction drawing sets (📄 [paper](https://arxiv.org/abs/2603.29199)). |
| Floor plans | [CubiCasa5K](https://github.com/CubiCasa/CubiCasa5k) | 📊 5,000 annotated raster floor plans. |
| Floor plans | [FloorPlanCAD](https://floorplancad.github.io) | 📊 Vector CAD floor plans for symbol spotting. |
| Floor plans | [Modified Swiss Dwellings](https://github.com/caspervanengelenburg/msd) | 📊 Large dataset of real Swiss apartment layouts for floor plan generation. |
| Floor plans | [RPLAN](http://staff.ustc.edu.cn/~fuxm/projects/DeepLayout/index.html) | 📊 80,000+ residential floor plans. |
| CAD drawings | [ArchCAD-400K](https://arxiv.org/abs/2503.22346) | 📊 Large-scale architectural CAD drawing dataset. |
| BIM / IFC | [IFCNet](https://ifcnet.e3d.rwth-aachen.de) | 📊 IFC entity dataset for BIM object classification. |
| 3D buildings | [BuildingNet](https://buildingnet.org) | 📊 Labelled 3D building meshes for part segmentation. |
| Indoor 3D | [Stanford S3DIS](http://buildingparser.stanford.edu/dataset.html) | 📊 Point clouds of large indoor spaces. A standard scan-to-BIM benchmark. |
| Indoor 3D | [ScanNet](http://www.scan-net.org) / [ScanNet++](https://kaldir.vc.in.tum.de/scannetpp/) | 📊 RGB-D and laser scans of indoor scenes with semantic labels. |
| Indoor 3D | [Matterport3D](https://niessner.github.io/Matterport/) | 📊 Large-scale RGB-D building-scale scenes. |
| Indoor 3D | [Structured3D](https://structured3d-dataset.org) | 📊 Synthetic photo-realistic indoor scenes with structural annotations. |
| Site vision | [SODA](https://arxiv.org/abs/2202.09554) | 📊 Construction site object detection. |
| Site vision | [VCVW-3D](https://arxiv.org/abs/2305.17927) | 📊 Synthetic construction vehicles and workers in 3D. |
| Energy | [Building Data Genome 2](https://github.com/buds-lab/building-data-genome-project-2) | 📊 Meter data from 3,000+ non-residential buildings. |
| Energy | [ResStock](https://resstock.nrel.gov) / [ComStock](https://comstock.nrel.gov) | 📊 NREL building stock energy models for the US. |
| Geospatial | [Overture Maps](https://overturemaps.org) | 📊 Open global building footprints and places. |
| Robotics | [Open X-Embodiment](https://robotics-transformer-x.github.io) | 📊 Cross-embodiment robot learning data. |

---

## Research Papers & Surveys

Papers for specific tools, datasets and methods sit next to them in the sections above, marked 📄. This section holds surveys and foundational work that do not belong to a single section.

**Surveys & overviews**
- 📄 [A Review of LLMs and Their Applications in the AEC Industry](https://link.springer.com/article/10.1007/s10462-025-11241-7) - *Artificial Intelligence Review*, 2025.
- 📄 [Exploring Gen-AI Applications in Building Research and Industry: A Review](https://arxiv.org/abs/2410.01098) - 2024.
- 📄 [GPT Models in Construction Industry: Opportunities, Limitations, and a Use Case Validation](https://arxiv.org/abs/2305.18997) - 2023.
- 📄 [Deep Learning in the Construction Industry: A Review of Present Status and Future Innovations](https://doi.org/10.1016/j.jobe.2020.101827) - *Journal of Building Engineering*, 2020. Covers site planning, health and safety and cost prediction, and discusses black-box, ethics and GDPR limitations.

**Foundational work**
- 📄 [House-GAN](https://arxiv.org/abs/2003.06988) - Relational GAN for graph-constrained house layout generation, the predecessor of [House-GAN++](#generative--computational-design).
- 📄 [RT-2: Vision-Language-Action Models](https://arxiv.org/abs/2307.15818) - Showed that web-scale vision-language knowledge transfers to robot control.

**Key journals**
- [Automation in Construction](https://www.sciencedirect.com/journal/automation-in-construction)
- [Advanced Engineering Informatics](https://www.sciencedirect.com/journal/advanced-engineering-informatics)
- [ASCE Journal of Computing in Civil Engineering](https://ascelibrary.org/journal/jccee5)
- [ITcon – Journal of Information Technology in Construction](https://www.itcon.org)
- [Construction Robotics (Springer)](https://link.springer.com/journal/41693)
- [International Journal of Architectural Computing](https://journals.sagepub.com/home/jac)

---

## Trust & Governance

> AI in AEC operates where errors become physical: a wrong load path, a missed fire-stopping detail, a robot beside a worker. Governance is not a final checkbox. It is part of the system design.

- [RICS Responsible Use of AI in Surveying Practice](https://www.rics.org/content/dam/ricsglobal/documents/standards/Responsible-use-of-artificial-intelligence-in-surveying-practice_September-2025.pdf) - The first global professional standard for AI in built-environment practice, mandatory since March 2026.
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) - Voluntary framework for mapping, measuring and managing AI risk.
- [ISO/IEC 42001](https://www.iso.org/standard/81230.html) - International standard for AI management systems.
- [EU AI Act](https://artificialintelligenceact.eu) - Risk-based EU regulation. Relevant to AI in safety components, critical infrastructure and worker monitoring.
- [ISO 19650](https://www.iso.org/standard/68078.html) - Information management. AI outputs that enter the common data environment inherit its governance obligations.

**Practitioner checklist for deploying AI on a project:**
1. **Accountability:** name the professional who signs off every AI-assisted output.
2. **Traceability:** log prompts, model versions, tool calls and source documents (see [Agent Observability](#agent-observability--evaluation)).
3. **Verification:** check outputs against deterministic rules (IDS, code checkers, structural analysis) before acceptance.
4. **Data rights:** confirm that client, contractual and IP terms allow model training or third-party processing.
5. **Human & site safety:** risk-assess any Physical AI against relevant machinery and site-safety regulations.
6. **Bias & equity:** test generative design and planning tools for outcomes that disadvantage communities or users.

---

## Communities, Events & Media

**Communities**
- [AEC Hackathon](https://aechackathon.com) - Global hackathon series for construction technology.
- [OSArch](https://osarch.org) - Open-source architecture community.

**Academic conferences**
- [ACADIA](https://acadia.org) - Association for Computer Aided Design in Architecture.
- [eCAADe](https://ecaade.org) - Education and research in computer-aided architectural design in Europe.
- [CAADRIA](https://caadria.org) - Computer-aided architectural design research in Asia.
- [ISARC / IAARC](https://www.iaarc.org) - International Symposium on Automation and Robotics in Construction.
- [EC³](https://ec-3.org) - European Conference on Computing in Construction.
- [CIB W78 Proceedings (CUMINCAD/SciX)](https://itc.scix.net) - IT in construction research archive.
- [Smartgeometry](https://www.smartgeometry.org) - Computational design workshops and conference.

**Industry events & media**
- [NXT BLD](https://nxtbld.com) - AEC Magazine's conference on emerging AEC technology.
- [AEC Magazine](https://aecmag.com) - In-depth coverage of AEC technology and AI.
- [Geo Week News](https://www.geoweeknews.com) - Reality capture, geospatial and digital twins.
- [Construction Dive](https://www.constructiondive.com) - Construction industry news, including robotics and AI funding.
- [The Robot Report](https://www.therobotreport.com) - Robotics industry news, including construction robotics.
- [Tom Budd](https://www.tom-budd.com/) - Portfolio of a London-based architectural designer, visualiser and digital tutor at the Bartlett School of Architecture.

---

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

## License

Released under the [MIT License](LICENSE).

*Last reviewed: October 2026.*
