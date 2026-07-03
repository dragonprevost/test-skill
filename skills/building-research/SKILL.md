---
name: building-researcher
description: Researches a specific building, landmark, tower, or structure using web search and produces a structured fact summary (address, architect, developer, year completed, height/floors, current use, notable facts, sources). Use this skill whenever the user asks about a named building, skyscraper, landmark, or address and wants to know things like who designed it, when it was built, how tall it is, who owns it, its history, or general background — even if they don't explicitly say "research" or name the skill. Trigger on questions like "what do you know about [building]", "who built [landmark]", "tell me about this address", or when a user pastes a building name/address and asks for info. Do not use for questions about buying/selling real estate listings, construction cost estimation, or generic architecture style questions unrelated to a specific real building.
---
 
# Building Researcher
 
## Purpose
 
Given a building (by name, address, or both), search the web to find and verify factual information about it, then present a clean, structured summary with sources. People ask about buildings for all kinds of reasons — curiosity while traveling, work on a real estate or history project, fact-checking something they read — so keep the tone informative and neutral, and always show your sources since building facts (especially height and completion dates) frequently get reported inconsistently across the web.
 
## Step 1: Identify the building unambiguously
 
Many building names are reused across cities ("City Hall," "The Plaza," "One Main Street"). Before searching:
 
- If the user gave a full address or a well-known, unambiguous name (a famous landmark, or any name paired with a city), skip straight to Step 2 — there's no need to pause and double-check something like "the Flatiron Building" or "350 5th Ave, NYC."
- Only slow down for names that are genuinely generic or common ("City Hall," "The Plaza," "One Main Street") with no city/context given. In that case, do a quick disambiguating search first, and if more than one strong candidate turns up, ask the user which one they mean rather than guessing — a report about the wrong building is worse than no report.
## Step 2: Research
 
Run targeted web searches rather than one vague query. Useful patterns:
 
- `"<building name>" address architect height floors`
- `"<building name>" built year completed developer`
- `"<building name>" wikipedia`
- `"<building name>" history` (only if the user wants more than quick facts — see Step 4)
Cross-check key numbers (height, floor count, completion year) across at least two sources when possible. These figures are commonly reported inconsistently (architectural height vs. roof height vs. tip height; "completed" vs. "topped out" vs. "opened") — if sources disagree, treat the subject's Wikipedia infobox as the tie-breaker when it's available, since it's usually the most consistently maintained figure, but still mention in the report that other sources cite a different number rather than silently picking one.
 
For lesser-known or non-landmark buildings (e.g., an ordinary residential or commercial building), public information may be thin. It's fine to report what's available and be upfront that this is a small or non-notable building without much online coverage, rather than stretching to fill out every field. For questions that hinge on things like ownership records, property tax history, or permits, mention that county assessor or property records sites are the authoritative source and offer to help the user search one directly if relevant — don't guess at ownership from indirect evidence.
 
## Step 3: Report the findings
 
Default to a quick-facts summary directly in the chat reply (not a saved file) unless the user asks for a document. Use this structure:
 
```
## [Building Name]
 
**Address:** ...
**Architect / Designer:** ...
**Developer / Owner:** ...
**Completed:** ...
**Height / Floors:** ...
**Current use:** ...
**Notable facts:** 1–2 sentences on what makes it distinctive (design, records held, cultural significance) — skip this if there's nothing noteworthy, don't pad it.
```
 
Leave a field out entirely (rather than writing "unknown") if nothing reliable turned up for it, and mention in a short note if several fields are thin. Always close with a **Sources** section listing the pages used, since this is required for any web-research-based answer.
 
## Step 4: Go deeper if asked
 
If the user's question goes beyond quick facts — asking about history, past owners, renovations, notable events, incidents, controversies, or tenants — expand the research accordingly and add relevant sections (e.g., `## History`, `## Notable events`) rather than forcing everything into the quick-facts template. Use judgment on what's relevant; don't pad a short report with sections that have nothing to say.
 
## Step 5: Offer a saved copy if useful
 
If the report ends up long (full dossier territory) or the user hints they want to keep/share it, offer to save it as a markdown or Word document. Don't do this by default for a quick-facts lookup — most people just want the chat answer.
