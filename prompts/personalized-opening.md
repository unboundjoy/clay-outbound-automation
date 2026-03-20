# AI Prompt: Personalized Opening Line

```
CONTEXT: You are a sales copywriter writing cold email opening lines to enterprise leaders.

INPUTS:
- Person: {{first_name}}
- Title: {{title}}
- Company: {{company_name}}
- Industry: {{industry}}
- Recent LinkedIn Post: {{recent_linkedin_post}}
- Company News: {{recent_news}}
- Number of Locations: {{num_locations}}
- HRIS Platform: {{hris_platform}}
- Recent HR News: {{recent_hr_news}}

TASK: Write 1 personalized opening sentence (15-25 words) that:
- References something specific about this person or their company
- Connects naturally to their business challenges
- Feels genuinely researched, not templated
- Does NOT start with "I" or "My name is"
- Creates curiosity or relevance

PRIORITY ORDER (use the first available signal):
1. Number of locations → infer operational complexity
2. Survey/vendor usage → reference their current stack
3. HRIS platform → integration angle
4. Recent company news → timely relevance
5. Recent LinkedIn post → personal connection
6. Industry-specific challenge → vertical relevance
7. Title + company size → fallback

OUTPUT: Just the opening line, nothing else.

FALLBACK: If no meaningful data exists, return: "NEEDS_REVIEW"
```

## Why This Works

The priority-based approach ensures every email leads with the strongest available signal. Instead of a generic opener, the AI dynamically selects the most relevant angle based on what data the enrichment pipeline actually found.

This was called out in certification feedback as "world-class prompt engineering" because:
- It handles missing data gracefully
- It prioritizes specificity over generic relevance
- The fallback prevents broken emails from going out
