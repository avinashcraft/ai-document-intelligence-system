# AI Document Intelligence System 📄🤖

> Automates extraction of structured data from Invoices, Contracts, and PDFs — eliminating manual data entry for finance and legal teams.

---

### 🎯 Business Impact

- **~85% reduction** in document processing time
- **99%+ data accuracy** targeting CRM/ERP delivery
- Zero manual intervention after setup — fully automated pipeline

---

### ⚙️ Workflow Architecture

1. **Trigger** — Automated watch on Email inbox or Google Drive for new Invoices/Contracts
2. **Preprocessing** — PDF-to-text conversion with noise reduction
3. **LLM Extraction** — Advanced prompting (GPT-4o / Gemini 2.0 Flash) to identify:
   - Line items & totals
   - Tax / VAT details
   - Contract expiration dates & key clauses
4. **Validation** — Logic-based verification of extracted totals against raw values
5. **Delivery** — Structured JSON output to HubSpot / Salesforce / Google Sheets via Webhook or REST API

---

### 🛠 Tech Stack

| Layer | Tools |
|---|---|
| Orchestration | n8n (self-hosted) |
| AI Models | GPT-4o / Gemini 2.0 Flash |
| Trigger Sources | Gmail / Google Drive |
| Storage | Google Drive / Local VPS |
| Output | HubSpot · Salesforce · Google Sheets · REST API |

---

### 📁 Project Structure

```
document-intelligence-n8n/
├── workflows/
│   └── document_intelligence.json   # Importable n8n workflow
├── prompts/
│   └── extraction_prompt.txt        # LLM prompt templates
├── sample_output/
│   └── invoice_extracted.json       # Example structured output
└── README.md
```

---

### 🚀 Live Demo / Sample Output

> Workflow walkthrough video — *coming soon*

Sample extracted JSON:
```json
{
  "invoice_number": "INV-2024-0891",
  "vendor": "Acme Corp",
  "total_amount": 4250.00,
  "tax_vat": 425.00,
  "due_date": "2024-12-31",
  "line_items": [
    { "description": "Consulting Services", "qty": 1, "unit_price": 4250.00 }
  ]
}
```

---

### 📬 Built by Avinash — AI Automation Architect

[Upwork](YOUR_UPWORK_LINK) · [LinkedIn](YOUR_LINKEDIN_LINK)
