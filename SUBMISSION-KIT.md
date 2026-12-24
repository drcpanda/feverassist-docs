# Fever Assistant — Directory, MCP Registry & Launch Submission Kit

Copy-paste-ready listings for submitting **`https://feverassist.com/`** across AI/MCP registries, medical directories, and product launch platforms.

---

## 1. AI / MCP / Agent Registries
*(Glama, Smithery, MCP.so, Awesome-MCP-Servers)*

- **Server Name:** `Fever Assistant MCP Server` (`fever-assistant-mcp`)
- **MCP Endpoint (Streamable HTTP):** `https://feverassist.com/mcp`
- **Server Card (SEP-1649):** `https://feverassist.com/.well-known/mcp/server-card.json`
- **A2A Agent Card:** `https://feverassist.com/.well-known/agent-card.json`
- **Agent Skills Index (v0.2.0):** `https://feverassist.com/.well-known/agent-skills/index.json`
- **OpenAPI 3.1 Spec:** `https://feverassist.com/openapi.json`
- **API Docs:** `https://feverassist.com/docs/api`
- **Auth:** None required for read-only public tools (`anonymous` access; see `https://feverassist.com/auth.md`)
- **Tools Exposed:** `get_fever_research`, `get_health_status` *(plus `get_fever_topics` metadata via `/api/seo`)*
- **Short Description:**
  > Evidence-based clinical fever research lookup (Europe PMC / PubMed), qSOFA/SIRS triage references, and tropical fever metadata (dengue, malaria, scrub typhus, enteric fever, leptospirosis, sepsis, TB, thyroid). Zero PHI stored.
- **Categories / Tags:** `healthcare`, `medical`, `clinical-decision-support`, `research`, `pubmed`, `remote-mcp`, `streamable-http`

### Direct Submission Links
- **Glama:** https://glama.ai/mcp/servers (add repository `https://github.com/drcpanda/feverassist-docs` — `glama.json` is included!)
- **Smithery:** https://smithery.ai/ (point to `https://feverassist.com/mcp` or GitHub repo — `smithery.json` is included!)
- **MCP.so:** https://mcp.so/submit
- **Awesome-MCP-Servers PR:** https://github.com/punkpeye/awesome-mcp-servers

### Ready-to-Paste `awesome-mcp-servers` Markdown Line
```markdown
- [drcpanda/feverassist-docs](https://github.com/drcpanda/feverassist-docs) 🌐 🩺 - Remote Streamable HTTP MCP server for [Fever Assistant](https://feverassist.com/) offering open-access fever research lookup (Europe PMC / PubMed) and clinical fever syndrome metadata (dengue, malaria, scrub typhus, typhoid, leptospirosis, sepsis, TB, thyroid). Zero PHI stored.
```

---

## 2. Product / Tool Launch Platforms
*(AlternativeTo, SaaSHub, Product Hunt)*

- **Name:** `Fever Assistant`
- **Website:** `https://feverassist.com/`
- **Pricing:** `Free`
- **Tagline (60 chars):** `Free, zero-PHI clinical fever triage & qSOFA decision tool`
- **Short Pitch:**
  > Evidence-based 8-step clinical fever decision support running 100% client-side in your browser. Real-time qSOFA, SIRS, MAP, Pulse Pressure, eGFR, 9 red-flag checks, 14-syndrome weighted differential diagnosis (dengue, malaria, scrub typhus, enteric fever, leptospirosis, sepsis, meningitis, thyroid), tiered investigation plan, lab interpretation, and Print/PDF SOAP reports — zero patient data transmitted (DPDP Act 2023 & HIPAA aligned).
- **Alternatives To (for AlternativeTo / SaaSHub tags):** `MDCalc`, `Symptomate`, `Epocrates`, `UpToDate Pathways` (positioning: free, zero-PHI, instant tropical & acute fever workflow)
- **Categories:** `Medical`, `Healthcare`, `Clinical Decision Support`, `Web App`, `Privacy`
- **Hero Image:** Upload `og-image.png` (`1200×630` PNG)

### First Maker Comment (for Product Hunt)
> Hi everyone — I'm Dr. Chittaranjan Panda. I built **Fever Assistant (feverassist.com)** to give clinicians, residents, and medical students a fast, distraction-free bedside workflow for acute, prolonged, and tropical fevers.
>
> Everything calculates **100% locally in your browser** — zero patient names, zero PHI uploaded, DPDP Act 2023 & HIPAA aligned. It includes qSOFA/SIRS/MAP/eGFR scoring, a 14-syndrome differential engine, tiered investigations, lab interpretation, Print/PDF SOAP export, and live open-access research via Europe PMC / PubMed.
>
> Try a pre-loaded clinical scenario directly: https://feverassist.com/?case=dengue_severe#assistant
>
> *(Educational & assistive CDS only — always correlate with bedside examination and emergency protocols.)*

### Direct Submission Links
- **AlternativeTo:** https://alternativeto.net/manage/new/
- **SaaSHub:** https://www.saashub.com/submit
- **Product Hunt:** https://www.producthunt.com/posts/new

---

## 3. Free Medical & FOAMed Outreach Email Template

**Subject:** Free, zero-PHI fever differential & qSOFA tool for your resource list

> Hi [Name / Team],
>
> I'm Dr. Chittaranjan Panda, creator of **Fever Assistant** (https://feverassist.com/) — a free, 100% client-side clinical decision support web app for evaluating acute, prolonged, and tropical fevers (no login required for triage, zero patient data uploaded).
>
> If your readers or students cover tropical fevers or sepsis triage, they may find these concise reference guides helpful:
> - Dengue Warning Signs & Fluid Triage: https://feverassist.com/guides/dengue-fever
> - Scrub Typhus & Eschar Recognition: https://feverassist.com/guides/scrub-typhus
> - Sepsis-3, qSOFA & SIRS Guide: https://feverassist.com/guides/sepsis-qsofa
> - Interactive Dengue Case Vignette: https://feverassist.com/?case=dengue_severe#assistant
>
> Happy to share feedback or update anything helpful for your audience.
>
> Best regards,  
> Dr. Chittaranjan Panda  
> https://feverassist.com/
