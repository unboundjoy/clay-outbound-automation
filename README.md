# Clay Outbound Automation

Full outbound workflow built in Clay — enrichment waterfalls, web scraping, ICP scoring, and AI-powered email personalization. Built as part of Clay Outbound Automation Certification (passed Feb 2026).

## Architecture

### Data Collection
- Native Clay enrichments for firmographic data (company size, industry, location)
- Claygent web scraping for compensation-specific signals (HRIS platforms, survey vendors, recent HR news)
- Creative data points like number of office locations to infer operational complexity

### ICP Scoring
- Dynamic scoring based on multiple firmographic signals
- Company size segmentation for routing
- Scored leads feed directly into personalization prompts

### Enrichment Waterfalls
- Multi-source enrichment with fallback logic
- Conditional runs to prevent API credit waste when data is missing
- Domain mismatch detection and validation

### AI Personalization
- Priority-based personalization: locations → surveys → HRIS → news
- Modular 5-component email structure (Subject, Opening, Problem Hook, Value Prop, CTA)
- Segment-specific prompt guidance based on job title
- Each email reads like it was written by someone who did their research

### Validation
- 10+ validation checks before approval
- AI credit error handling
- Word count limits on generated content
- Approval status field gates output quality

## Certification Feedback

> "Exceptional mastery of Clay's outbound capabilities with particularly strong innovation in AI-driven personalization and data collection strategy. The priority-based personalization framework and comprehensive validation system represent best-in-class implementation."
> — Clay Certification Team

[View certification on Credly](https://www.credly.com/badges/eeb9cb71-0421-4d7c-89e2-0724eb6dbbf3/linked_in_profile)

## Stack

Clay / Claygent / Claude Code / AI Personalization
