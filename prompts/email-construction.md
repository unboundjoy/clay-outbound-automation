# AI Prompt: Modular Email Construction

## Structure

Every email is built from 5 independent components, each generated or selected separately:

| Component | Method | Purpose |
|-----------|--------|---------|
| Subject Line | AI-generated | Curiosity/relevance hook |
| Opening | AI-generated | Personalized first line from research |
| Problem Hook | AI-generated | Industry/company-specific pain point |
| Value Prop | Segment-based template | Tailored by job title level |
| CTA | Segment-based template | Appropriate ask for seniority |

## Why Modular?

Most people use a single AI prompt to generate the entire email. That's a black box — you can't control tone, length, or quality at the component level.

By splitting into 5 components:
- Each piece can be QA'd independently
- Segment-specific guidance changes the value prop without rewriting the whole email
- If one component fails (e.g., no LinkedIn data for the opening), the fallback only affects that line
- A/B testing becomes possible at the component level

## Segment-Specific Guidance

```
SEGMENT RULES:
- Executive (VP+): Strategic language, ROI focus, peer company references
- Director: Process improvement, team productivity, compliance
- Manager: Daily workflow, time savings, practical benefits

Apply segment rules to: Subject Line, Value Prop, CTA
Do NOT apply to: Opening (always personalized), Problem Hook (always company-specific)
```

## Subject Line Prompt

```
INPUTS:
- First Name: {{first_name}}
- Company: {{company_name}}
- Title: {{title}}
- Pain Point: {{primary_pain}}
- Segment: {{segment}}

REQUIREMENTS:
- Max 50 characters
- No spam words (free, guaranteed, urgent, exclusive)
- Creates curiosity or relevance
- Tone matches segment level

OUTPUT:
Option 1: [subject]
Option 2: [subject]
Recommended: [1 or 2]
```

## Pain Point Analysis Prompt

```
INPUTS:
- Company: {{company_name}}
- Industry: {{industry}}
- Employee Count: {{employee_count}}
- Recent News: {{recent_news}}
- Contact Title: {{title}}

TASK: Identify the 1-2 most likely business challenges this company faces.

CONSIDER:
- Company size → complexity of operations
- Industry → vertical-specific challenges
- Recent news → hiring surge, restructuring, compliance
- Title level → VPs care about strategy, Directors about process, Managers about efficiency

OUTPUT FORMAT (JSON):
{
  "primary_pain": "[specific challenge]",
  "secondary_pain": "[backup challenge]",
  "confidence": "high|medium|low",
  "reasoning": "[1 sentence]"
}
```
