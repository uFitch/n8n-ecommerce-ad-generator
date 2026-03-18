# n8n-ecommerce-ad-generator

Automated daily ad creative generation for ecommerce products: Airtable → n8n → Gemini AI → Facebook-ready ad copies and image prompts.

![Pipeline](assets/pipeline.png)

## What It Does

A workflow automation system that:

1. **Reads** product data from Airtable (name, description, target audience)
2. **Generates** 3 unique Facebook ad copies per product via Gemini AI
3. **Creates** detailed image generation prompts for AI tools (KIE.AI, Midjourney, DALL-E)
4. **Saves** all results back to Airtable, organized by product and date

## Architecture

```
┌──────────────┐     ┌──────────────┐     ┌─────────────────┐
│  Airtable    │────▶│  n8n         │────▶│  Gemini AI      │
│  Product DB  │     │  Orchestrator│     │  Ad Copy Gen    │
└──────────────┘     └──────────────┘     └────────┬────────┘
                                                   │
                           ┌───────────────────────┘
                           ▼
                    ┌─────────────────┐     ┌──────────────┐
                    │  Gemini AI      │────▶│  Airtable    │
                    │  Image Prompt   │     │  Save Results│
                    └─────────────────┘     └──────────────┘
```

## Tech Stack

| Component | Tool | Why |
|-----------|------|-----|
| Orchestration | n8n (self-hosted) | Visual workflows, unlimited executions |
| Product Database | Airtable | Easy UI for non-technical users |
| AI Generation | Gemini API | Free tier, high quality output |
| Output | Airtable | Organized by product and date |

## Generated Output Per Product

| Field | Description |
|-------|-------------|
| Ad Copy 1 | Short, high-converting Facebook ad with hook + CTA |
| Ad Copy 2 | Alternative angle, different emotional trigger |
| Ad Copy 3 | Third variation for A/B testing |
| Image Prompt | Detailed prompt for AI image generation tools |
| Generated Date | Timestamp for tracking daily output |

## Quick Start

### Prerequisites

- n8n instance (self-hosted or cloud)
- Airtable account (free tier works)
- Gemini API key (free at aistudio.google.com)

### 1. Set Up Airtable

Create a base with these columns:

| Column | Type |
|--------|------|
| Product Name | Single line text |
| Description | Long text |
| Target Audience | Single line text |
| Ad Copy 1 | Long text |
| Ad Copy 2 | Long text |
| Ad Copy 3 | Long text |
| Image Prompt | Long text |
| Generated Date | Date |

Add your products with name, description, and target audience.

### 2. Configure Credentials

In the n8n workflow, update:
- Airtable API token in both HTTP Request nodes (GET and PATCH)
- Airtable Base ID and Table ID in the URLs
- Gemini API key in both Gemini nodes

### 3. Import Workflow

1. Open n8n → Workflows → Import from File
2. Upload `workflows/product-ad-creative-generator.json`
3. Update credentials as described above

### 4. Run

Trigger via webhook:
```bash
curl -X POST http://localhost:5678/webhook/generate-ads
```

Or set up a daily schedule trigger in n8n to run automatically.

## Customization

### Adding More Products

Simply add rows to Airtable. The workflow processes all products with a non-empty Product Name field.

### Changing Ad Style

Edit the prompt in the "Gemini: Generate Ad Copy" node. Current prompt generates short Facebook ad copies with hooks and CTAs. Adjust for different platforms (Instagram, Google Ads) or styles.

### Daily Scheduling

Replace the Webhook trigger with a Schedule trigger node in n8n:
1. Delete the Webhook node
2. Add Schedule Trigger → set to daily at your preferred time
3. Connect to "Get Products from Airtable"

## Rate Limits

Gemini free tier: 5-15 RPM depending on model. For 10+ products, add a Wait node (15s) between Gemini calls to avoid rate limiting.

## License

MIT
