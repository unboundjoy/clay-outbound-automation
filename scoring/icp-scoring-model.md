# ICP Scoring Model

## Scoring Formula

Dynamic lead scoring based on multiple firmographic and behavioral signals.

```javascript
LET(
  // Company fit
  size_score, IF(employee_count >= 5000, 25, IF(employee_count >= 1000, 15, 0)),

  // Title fit
  title_score, IF(title CONTAINS "VP|Director", 25, IF(title CONTAINS "Manager", 15, 0)),

  // Multi-location bonus (key qualifier)
  geo_score, IF(num_locations > 1, 20, 5),

  // Industry bonus
  industry_score, IF(industry CONTAINS target_verticals, 10, 5),

  // Intent signals
  signal_score, IF(recent_news CONTAINS intent_keywords, 10, 5),

  // Engagement
  engagement_score, IF(recent_linkedin_post != "", 5, 0),

  size_score + title_score + geo_score + industry_score + signal_score + engagement_score
)
```

**Max Score: 95**

## Signal Count (Lead Temperature)

Beyond the ICP score, a separate signal counter tracks qualifying signals:

```javascript
LET(
  signal_1, IF(uses_competitor_software, 1, 0),
  signal_2, IF(is_hiring_related_roles, 1, 0),
  signal_3, IF(is_multi_geo, 1, 0),
  signal_4, IF(has_intent_news, 1, 0),
  signal_5, IF(has_partner_tech, 1, 0),
  signal_6, IF(employee_count >= 5000, 1, 0),
  signal_7, IF(job_post_revealed_tech_stack, 1, 0),

  total_signals
)
```

## Lead Temperature Rating

```
4+ signals  →  HOT - Priority Outreach
2-3 signals →  WARM - Strong Fit
1 signal    →  COOL - Standard Outreach
0 signals   →  COLD - Low Priority
```

## Segmentation

Leads are segmented by title for messaging:

| Segment | Criteria | Messaging Focus |
|---------|----------|-----------------|
| Executive | VP, Chief, Head of | Strategic ROI, board visibility, scale |
| Director | Director | Process efficiency, team productivity |
| Manager | Manager, Senior | Daily workflow, time savings, automation |

Segmentation feeds directly into the AI personalization prompts — different segments receive different value props, CTAs, and tone.

## Why This Works

Most lead scoring is binary (fits ICP or doesn't). This model:
- Weights multiple dimensions independently
- Stacks signals to surface the hottest leads
- Feeds scoring data directly into personalization prompts
- Separates "how good is the fit" (ICP score) from "how many buying signals exist" (signal count)
