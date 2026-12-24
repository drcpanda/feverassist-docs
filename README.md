<div align="center">

<img src="./og-image.png" alt="Fever Assistant — Evidence-Based Fever Triage, Differential Diagnosis & Investigation Support" width="100%" />

# 🌡️ Fever Assistant (`feverassist.com`)
### Clinical Fever Differential Diagnosis Cheatsheet, Open-Access Reference & Agent Discovery Guide

[![Live Site](https://img.shields.io/badge/Live%20App-feverassist.com-0d9488?style=for-the-badge)](https://feverassist.com/)
[![Agent Readiness](https://img.shields.io/badge/Agent--Native-Level%205-0284c7?style=for-the-badge)](https://feverassist.com/.well-known/agent-card.json)
[![Privacy](https://img.shields.io/badge/Privacy-Zero%20PHI%20%7C%20100%25%20Client--Side-10b981?style=for-the-badge)](https://feverassist.com/#compliance)
[![MCP Server](https://img.shields.io/badge/MCP-SEP--1649%20Ready-4f46e5?style=for-the-badge)](https://feverassist.com/.well-known/mcp/server-card.json)

**Try the free, instant, privacy-first 8-step triage engine:** **[https://feverassist.com/](https://feverassist.com/)**

</div>

---

## 📋 Quick Clinical Fever Differential Cheatsheet

> Full printable reference: **[CHEATSHEET.md](./CHEATSHEET.md)**

| Syndrome | Key Clinical Pattern | Bedside / Exposure Clue | Typical Lab Hallmark | First-Line Confirmation | Full Guide |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Dengue / Severe Dengue** | Abrupt fever, retro-orbital pain, severe myalgia, warning signs days 3–7 | Urban mosquito exposure, flushing rash, petechiae, narrow PP | Leukopenia, thrombocytopenia, rising Hct (≥20%) | NS1 Antigen (Days 1–5) / IgM ELISA (Day 5+) | [Read Guide →](https://feverassist.com/guides/dengue-fever) |
| **Malaria (*P. falciparum / vivax*)** | Intermittent spikes with violent rigors & drenching sweats | Endemic travel, pallor, splenomegaly, jaundice | Anemia, thrombocytopenia, elevated bilirubin | Thick & thin smear + dual-antigen RDT | [Read Guide →](https://feverassist.com/guides/malaria) |
| **Scrub Typhus** | Acute fever 5–14 days, headache, dry cough, multiorgan risk | Bush/farm exposure, painless necrotic **eschar** | Thrombocytopenia, mild transaminitis (AST > ALT) | Scrub Typhus IgM ELISA / PCR | [Read Guide →](https://feverassist.com/guides/scrub-typhus) |
| **Enteric Fever (Typhoid)** | Step-ladder gradual fever, GI discomfort, malaise | Unsafe water/food, **Faget's sign**, rose spots | Normal/low WBC, eosinopenia, mild AST/ALT rise | Blood culture (week-1 gold standard) | [Read Guide →](https://feverassist.com/guides/enteric-fever) |
| **Leptospirosis** | High fever, severe calf myalgia, headache, hepatorenal risk | Flood/stagnant water, non-purulent **conjunctival suffusion** | Leukocytosis, AKI, hyperbilirubinemia, low platelets | Leptospira IgM ELISA / PCR / MAT | [Read Guide →](https://feverassist.com/guides/leptospirosis) |
| **Sepsis / Septic Shock** | Fever or hypothermia + acute organ dysfunction | Hypotension, tachypnea, altered mentation, CRT > 3s | Lactate > 2 mmol/L, elevated PCT/CRP, WBC extremes | 2 sets blood cultures + Sepsis-3 Hour-1 bundle | [Read Guide →](https://feverassist.com/guides/sepsis-qsofa) |
| **Subacute Thyroiditis / Thyroid Storm** | Prolonged fever, anterior neck pain, disproportionate tachycardia | Tender goiter, tremor, heat intolerance ([allthyroid.com](https://allthyroid.com/)) | Suppressed TSH, elevated Free T4/T3, high ESR/CRP | TSH, Free T4, Free T3, ESR | [Read Guide →](https://feverassist.com/guides/thyroid-fever) |

---

## 🎯 Interactive Clinical Case Challenges (Try Live)

Launch a pre-loaded clinical scenario directly in your browser (zero login required for Steps 1–7):

- **[Acute Tropical — Severe Dengue](https://feverassist.com/?case=dengue_severe#assistant)** (Day 5 fever, narrow PP, platelets 42k, NS1+)
- **[Severe Malaria — *P. falciparum*](https://feverassist.com/?case=malaria_severe#assistant)** (Rigors, altered sensorium, jaundice, Hb 8.2)
- **[Prolonged Fever — Typhoid / Scrub Typhus](https://feverassist.com/?case=enteric_scrub#assistant)** (Day 10 fever, eschar, Faget's sign)
- **[Critical Emergency — Sepsis / Meningitis](https://feverassist.com/?case=meningitis_sepsis#assistant)** (Shock, meningism, lactate 4.6)

---

## 📚 All 7 Clinical Fever Reference Guides

1. **[Dengue & Severe Dengue Triage Guide](https://feverassist.com/guides/dengue-fever)**
2. **[Malaria Differential & RDT Diagnostic Guide](https://feverassist.com/guides/malaria)**
3. **[Scrub Typhus & Eschar Recognition Guide](https://feverassist.com/guides/scrub-typhus)**
4. **[Enteric Fever (Typhoid & Paratyphoid) Workup](https://feverassist.com/guides/enteric-fever)**
5. **[Leptospirosis & Weil Disease Screening Guide](https://feverassist.com/guides/leptospirosis)**
6. **[Sepsis-3, qSOFA & SIRS Bedside Calculator Guide](https://feverassist.com/guides/sepsis-qsofa)**
7. **[Thyroid Problems, Subacute Thyroiditis & Fever](https://feverassist.com/guides/thyroid-fever)** *(companion thyroid resources at [allthyroid.com](https://allthyroid.com/))*

---

## 🤖 Agent-Native & Open-Access Developer Endpoints

`feverassist.com` is **Level 5 (Agent-Native)** and supports clean machine-readable discovery:

| Standard | URL |
| :--- | :--- |
| **Markdown for Agents** | Send `Accept: text/markdown` to any page on `https://feverassist.com/` |
| **Overview (`llms.txt`)** | [`https://feverassist.com/llms.txt`](https://feverassist.com/llms.txt) |
| **API Catalog (RFC 9727)** | [`https://feverassist.com/.well-known/api-catalog`](https://feverassist.com/.well-known/api-catalog) |
| **OpenAPI 3.1 Spec** | [`https://feverassist.com/openapi.json`](https://feverassist.com/openapi.json) |
| **API Documentation** | [`https://feverassist.com/docs/api`](https://feverassist.com/docs/api) |
| **Free Fever Research API** | `GET https://feverassist.com/api/research?topic=dengue` |
| **Auth.md Discovery** | [`https://feverassist.com/auth.md`](https://feverassist.com/auth.md) |
| **OAuth / OIDC Discovery** | [`https://feverassist.com/.well-known/openid-configuration`](https://feverassist.com/.well-known/openid-configuration) |
| **OAuth PRM (RFC 9728)** | [`https://feverassist.com/.well-known/oauth-protected-resource`](https://feverassist.com/.well-known/oauth-protected-resource) |
| **A2A Agent Card** | [`https://feverassist.com/.well-known/agent-card.json`](https://feverassist.com/.well-known/agent-card.json) |
| **Agent Skills Index (v0.2.0)** | [`https://feverassist.com/.well-known/agent-skills/index.json`](https://feverassist.com/.well-known/agent-skills/index.json) |
| **MCP Server Card (SEP-1649)** | [`https://feverassist.com/.well-known/mcp/server-card.json`](https://feverassist.com/.well-known/mcp/server-card.json) |
| **Web Bot Auth JWKS** | [`https://feverassist.com/.well-known/http-message-signatures-directory`](https://feverassist.com/.well-known/http-message-signatures-directory) |

---

## 🔗 Embed / Cite Fever Assistant

```html
<a href="https://feverassist.com/" target="_blank" rel="noopener">Fever Assistant — Evidence-Based Fever Triage &amp; Differential Diagnosis</a>
```

**Suggested citation:**
> Panda, C. (2026). *Fever Assistant: Evidence-Based Fever Triage, Differential Diagnosis & Investigation Support* (v3.5). https://feverassist.com/

---

## ⚖️ Medico-Legal & Privacy Notice

- Strictly an **assistive Clinical Decision Support (CDS)** and educational resource. Does not practice medicine or replace bedside examination by a Registered Medical Practitioner (RMP) or emergency protocols (ACLS / ATLS / Sepsis-3).
- Runs **100% client-side** in the browser with **zero Protected Health Information (PHI)** transmitted or stored (aligned with India's DPDP Act 2023, HIPAA, and GDPR).

---

© 2026 **Dr. Chittaranjan Panda**. All Rights Reserved.  
Main Platform: **[https://feverassist.com/](https://feverassist.com/)** &bull; Related Thyroid Resource: **[https://allthyroid.com/](https://allthyroid.com/)**
