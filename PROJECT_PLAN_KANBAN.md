# 🧭 Zerixa Interim Kanban Board (Pre-VA Data Phase)

### 🟦 **To Do**

| Task | Repo | Deliverable | Owner | Priority | Notes |
|------|------|--------------|--------|-----------|--------|
| Define detailed doc use cases (invoice, contract, proposal, brief) | `zerixa-docintelligence` | `docs/product/usecases.md` | You | 🔥 High | Link back to freelancer pains once VA data arrives |
| Create initial output field schemas per doc type | `zerixa-contracts` | `schemas/document_intelligence/*.schema.json` | You | High | E.g. `invoice_meta.schema.json`, `contract_terms.schema.json` |
| Collect anonymized sample docs (3–5 each type) | `zerixa-docintelligence` | `data/samples/` | You | High | Use to test extraction pipeline |
| Write draft Verification Policy | `zerixa-docintelligence` | `docs/architecture/verification-policy.md` | You | High | Common format across all products |
| Create metrics folder for COO observation loop | `zerixa-followup` & `zerixa-docintelligence` | `data/metrics/` | You | Med | Store weekly metrics JSON files |
| Build base verification script | `zerixa-docintelligence` | `scripts/verify_outputs.py` | You | Med | Cross-field & presence checks |
| Design COO weekly summary template | `zerixa-coo` | `docs/product/coo_summary_template.md` | You | Med | What AI COO reports weekly |
| Map system integration (data flow diagram + doc) | all | `docs/architecture/system-integration.md` | You | Med | Gmail → Follow-Up → Doc Intelligence → COO |
| Prepare VA data import pipeline | `zerixa-coo` | `scripts/import_va_data.py` | You | Med | Converts VA CSV → Markdown + JSON |
| Add AI COO evolution doc | `zerixa-docintelligence` | `docs/architecture/ai-coo-evolution.md` | You | Low | Explain signal flow for COO training |

---

### 🟨 **In Progress**

| Task | Repo | Deliverable | Notes |
|------|------|--------------|--------|
| VA dataset collection | — | ~15 pilot entries pending | Wait for initial data to analyze patterns |
| Follow-Up Agent direction validation | `zerixa-followup` | Discovery interviews | Helps decide if doc intelligence takes lead |

---

### 🟩 **Done**

| Task | Repo | Deliverable |
|------|------|--------------|
| Zerixa-Followup repo structure complete | `zerixa-followup` | ✅ |
| Zerixa-COO repo structure complete | `zerixa-coo` | ✅ |
| Zerixa-Contracts repo finalized | `zerixa-contracts` | ✅ |
| Zerixa-DocIntelligence repo skeleton created | `zerixa-docintelligence` | ✅ |
| VA playbook and briefs updated (v2) | — | ✅ |

---

### 🧠 **Weekly Review Checklist**
Each weekend (30–45 mins):
- [ ] Review all “To Do” items for progress.
- [ ] Log any new learnings in `zerixa-coo/data/insights/week_<num>.md`.
- [ ] Update metrics JSONs under `data/metrics/`.
- [ ] Record AI COO’s summary or recommendations (manually for now).
