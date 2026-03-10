# ImJustABill Product Roadmap: The Autonomous Civic Engine

## Core Objective
Build a clear, accessible civic platform capable of ingesting raw legislative bills across multiple jurisdictions (Federal, State, and Municipal). The system must parse dense legalese into objective, "normal person" translations, automatically source bipartisan perspectives, perform rigorous fact-checking, trace financial backing, expose hidden "pork," and present the data in a hyper-digestible format that answers the ultimate questions: "How does this affect me, and who is paying for it?"

## Global Data Model
These collections must be provisioned in PocketBase to support the backend phases.

```json
[
  {"name": "legislative_nodes", "type": "base", "schema": [
    {"name": "node_id", "type": "text"},
    {"name": "jurisdiction", "type": "select", "options": ["federal", "state", "municipal"]},
    {"name": "raw_content", "type": "text"},
    {"name": "vector", "type": "json"},
    {"name": "version_history", "type": "json"}
  ]},
  {"name": "translated_summaries", "type": "base", "schema": [
    {"name": "source_node_id", "type": "text"},
    {"name": "markdown_content", "type": "text"},
    {"name": "public_slug", "type": "text"},
    {"name": "views", "type": "number"},
    {"name": "civic_shares", "type": "number"}
  ]},
  {"name": "bipartisan_sources", "type": "base", "schema": [
    {"name": "bill_id", "type": "text"},
    {"name": "stance", "type": "select", "options": ["support", "oppose", "neutral"]},
    {"name": "draft_quote", "type": "text"},
    {"name": "source_url", "type": "text"},
    {"name": "status", "type": "select", "options": ["pending", "approved", "rejected", "rate_limited"]}
  ]},
  {"name": "fact_checks", "type": "base", "schema": [
    {"name": "claim_made", "type": "text"},
    {"name": "verdict", "type": "select", "options": ["true", "mostly_true", "mixed", "mostly_false", "false"]},
    {"name": "evidence_summary", "type": "text"},
    {"name": "current_status", "type": "select", "options": ["running", "concluded", "failed"]}
  ]},
  {"name": "financial_ties", "type": "base", "schema": [
    {"name": "bill_id", "type": "text"},
    {"name": "sponsor_id", "type": "text"},
    {"name": "top_pac_donors", "type": "json"},
    {"name": "lobbying_groups_involved", "type": "json"}
  ]},
  {"name": "detected_anomalies", "type": "base", "schema": [
    {"name": "bill_id", "type": "text"},
    {"name": "anomaly_type", "type": "select", "options": ["pork_rider", "model_legislation", "loophole"]},
    {"name": "flagged_text", "type": "text"},
    {"name": "plain_english_explanation", "type": "text"}
  ]},
  {"name": "historical_precedents", "type": "base", "schema": [
    {"name": "target_bill_id", "type": "text"},
    {"name": "similar_past_bill_id", "type": "text"},
    {"name": "jurisdiction_of_past_bill", "type": "text"},
    {"name": "empirical_outcomes", "type": "text"}
  ]}
]
```

## Phase 1: Civic Feed & Editor Dashboard
Type: Frontend UI + Backend State
Goal: Establish the public-facing civic feed and an internal dashboard to monitor and approve translations. The design should feel clean, educational, and accessible (like a modern news site), not a technical tool.
Engineering Requirements:
- Implement the React UI with PocketBase integration.
- Ensure core views exist: Public Bill Feed, Translation Pipeline, Fact-Check Queue, Transparency Dashboard, and Growth/Impact Analytics.

## Phase 2: The Multi-Jurisdiction Crawler (Ingester Agent)
Type: Pure Python Backend (requires_design: false)
Goal: Build the brain that allows ImJustABill to find, scrape, and understand raw legislation from all levels of government.
Engineering Requirements:
- Create an IngesterAgent class.
- It must have methods to scrape Congress.gov APIs, state-level legislative endpoints (e.g., LegiScan), and municipal city council portals/PDFs.
- It must chunk dense legalese into logical parts (Sections/Articles) and use a local embedding model (e.g., SentenceTransformers or an API) to create vectors.
- It must extract metadata and relationships, saving them to the legislative_nodes table.

## Phase 3: The "Normal Person" Translator & Microsite Generator
Type: Pure Python Backend (requires_design: false)
Goal: Intercept dense legislative text, break it into digestible parts, and generate customized plain-English summaries.
Engineering Requirements:
- Create a TranslatorAgent class that accepts a raw text chunk.
- Query the legislative_nodes table for semantic context.
- Generate a customized Markdown breakdown detailing "The TL;DR", "Who it impacts", and "What it costs", strictly targeting an 8th-grade reading level.
- Save the generated summary to the translated_summaries table (containing the public link imjustabill.com/b/[slug]).

## Phase 4: The Bipartisan Scout Sub-Agent
Type: Pure Python Backend (requires_design: false)
Goal: Autonomously scour the web to find the strongest arguments both supporting and opposing the legislation to eliminate platform bias.
Engineering Requirements:
- Create a ScoutAgent.
- For every translated bill, formulate search queries (via SerpAPI/Tavily) targeting think tanks, news outlets, and advocacy groups.
- Gather at least one strong "support" and one "oppose" argument, extract the core quote, and save it to the bipartisan_sources table with status="pending".

## Phase 5: The Empirical Verifier (Fact-Check Agent)
Type: Pure Python Backend (requires_design: false)
Goal: Prevent politicians and pundits from spreading unverified claims regarding the legislation.
Engineering Requirements:
- Create a FactCheckAgent.
- It must extract rigid factual claims from the bill text and the bipartisan_sources (e.g., "This bill will cost $5 billion over 10 years" or "Crime rose 20%").
- It must query objective, non-partisan datasets (CBO reports, FRED, Census data) to evaluate the claim.
- Generate a verdict with explanatory evidence, saved to the fact_checks table.

## Phase 6: Source Verification & Anti-Hallucination Sandboxing
Type: Infrastructure & Safety (requires_design: false)
Goal: Prevent the Scout and Fact-Check agents from publishing hallucinated URLs, fake reports, or broken citations.
Engineering Requirements:
- Update the ScoutAgent and FactCheckAgent workflows.
- Before saving a draft source, the system must execute an ephemeral HTTP GET request to the target URL.
- Use BeautifulSoup (or similar) to verify a 200 OK status and ensure the cited quote actually exists within the page's DOM. If it fails, the agent must discard the source and regenerate the search.

## Phase 7: Voice Calibration & The Neutrality Editor
Type: AI Orchestration (requires_design: false)
Goal: Make the platform sound completely objective, stripping out polite LLM clichés and accidental partisan bias.
Engineering Requirements:
- Create an EditorAgent prompt designed purely for stylistic rewriting and neutrality enforcement.
- Plumb the EditorAgent into the Translator and Fact-Checker output pipelines. It must scrub the generated text against a "Neutrality Vector" and rewrite it to sound surgically objective and plain-spoken before flagging it as ready for publication.

## Phase 8: Threaded Context Memory (The Amendment Tracker)
Type: AI Orchestration (requires_design: false)
Goal: Allow the system to intelligently track bills as they are amended, debated, and voted on over time, rather than starting from scratch.
Engineering Requirements:
- Update the legislative_nodes schema handling to append and read from a version_history JSON field.
- Update the TranslatorAgent prompt so it can read previous translations to generate "V2 Diffs" (e.g., "What changed in this amendment") when a bill moves from Committee to the Floor or gets gutted by a rider.

## Phase 9: Operational Cost Control & Approval Gates
Type: Backend Hardening (requires_design: false)
Goal: Protect the API budget from massive omnibus bills and enforce strict human-in-the-loop overrides for sensitive civic data.
Engineering Requirements:
- Implement "The Filibuster": A module that tracks daily LLM tokens and external API scraping hits, automatically flipping the system to a 'rate_limited' paused state at 90% budget utilization.
- Implement "Two-Brain Approval Gates": Enforce strict human execution in the React UI. The backend is allowed to draft fact-checks and plain-English summaries, but they are hard-blocked from public viewing until a human clicks "Approve" in the Command Center.

## Phase 10: The Data Janitor Sub-Agent
Type: Pure Python Backend (requires_design: false)
Goal: Prevent context window bloat and maintain an accurate representation of active legislative sessions.
Engineering Requirements:
- Create a DataJanitorAgent that runs as a background process.
- It must periodically scan external civic APIs to flag dead bills, vetoes, or expired sessions, pruning or archiving the vector DB to keep the active RAG context window pristine and fast.

## Phase 11: The Localizer & Impact Loop (Engagement Agent)
Type: Pure Python Backend (requires_design: false)
Goal: Measure the true ROI of the platform by driving localized civic engagement based on zip codes.
Engineering Requirements:
- Create an EngagementAgent.
- Update the summary generation logic to extract affected demographics and localized geo-tags (city/state).
- The Engagement Agent must automatically draft concise email/SMS digests for opted-in users (e.g., "A new zoning bill impacts your Denver neighborhood") containing tracking identifiers to measure true civic shares/views originating from the translated_summaries.

## Phase 12: The "Follow the Money" Tracker (Transparency Agent)
Type: External API Integration (requires_design: false)
Goal: Expose the financial motivations behind a bill by connecting sponsors to campaign finance data and active lobbying.
Engineering Requirements:
- Create a TransparencyAgent.
- Integrate with external APIs like OpenSecrets, ProPublica Campaign Finance, or state-level ethics databases.
- When a bill is ingested, extract the primary sponsors and query the top industries, corporate PACs, and registered lobbyists funding those specific politicians.
- Cross-reference the bill's subject matter (e.g., "Telecom Deregulation") with the donors (e.g., "ISPs") to automatically flag high-correlation financial interests and save them to the financial_ties table for a public "Who is funding this?" UI widget.

## Phase 13: The Ghostwriter & Trojan Horse Scanner (Audit Agent)
Type: Semantic AI Analysis (requires_design: false)
Goal: Expose unrelated "pork barrel" spending, sneaky riders, and copy-pasted "dark money" legislation that politicians didn't actually write.
Engineering Requirements:
- Create an AuditAgent that runs a semantic divergence check on the chunked legislative_nodes.
- The Pork Sniffer: Establish a "Core Subject Vector" based on the bill's title. Mathematically flag any text chunks that violently diverge from the core subject (e.g., finding a clause about "Dairy Tariffs" buried on page 800 of a "Highway Infrastructure" bill) and tag them as pork_rider.
- The Ghostwriter Detective: Run vector string-matching against known open-source databases of "Model Legislation" (bills pre-written by special interest groups, corporate think tanks, or groups like ALEC/ACLU). If a match >80% is found, flag the bill so users know its true origin.

## Phase 14: The Precedent & Outcomes Engine (Historian Agent)
Type: RAG / Advanced Context Search (requires_design: false)
Goal: Answer the most important voter question: "Has this been tried before, and did it actually work?"
Engineering Requirements:
- Create a HistorianAgent.
- Use the vector database to search for highly similar bills passed in other jurisdictions in the past (e.g., if a city proposes a "Mansion Tax," find a semantically identical tax passed in Los Angeles two years ago).
- Query empirical databases (Bureau of Labor Statistics, Census, FBI Crime Stats) to extract the statistical reality from after the historical bill was passed (e.g., "Projected revenue was $50M, actual revenue was $15M").
- Append a "Historical Precedent" section to the translated summary to ground political promises in historical reality.

## Phase 15: The "How Does This Affect ME?" Calculator (Personalization Agent)
Type: AI Logic & Dynamic UI (requires_design: true)
Goal: Move legislation from abstract policy to direct, personalized real-world impact based on the user's specific lifestyle.
Engineering Requirements:
- Build a lightweight frontend module where users can input anonymous demographic tags (e.g., "Renter," "Small Business Owner," "Makes under $75k," "Parent," "Gun Owner").
- Create a PersonalizationAgent that takes the legislative_nodes and cross-references them against the selected user profile.
- The agent must generate a dynamic, localized 3-bullet-point list for the user detailing specific tax changes, compliance requirements, or benefits uniquely applicable to them.
- Safety constraint: The agent must strictly cite the exact section and page number of the bill for every claim it makes to prevent hallucinated legal/tax advice.

## Phase 16: "Show Your Work" UI & The Accountability Loop
Type: Frontend UI + Graph Mapping (requires_design: true)
Goal: Earn the absolute trust of highly skeptical users by allowing them to audit the AI's logic, and hold politicians accountable for their votes.
Engineering Requirements:
- Traceable UI: Update the React frontend so every claim, translation, and fact-check generated by the agents features a footnote toggle. When clicked, the UI must split-screen: showing the plain-English summary on the left, and auto-scrolling to the exact highlighted sentence in the raw PDF/HTML of the original bill on the right.
- The Whip Agent: Create a background process that monitors legislative roll-call voting APIs. When a bill passes or fails, automatically scrape the final Yes/No votes. Connect this to the user's zip code so the UI displays: "Here is how YOUR specific Representative voted on this bill," along with an AI-generated, highly specific script to call their office to thank or criticize them based on the user's stance.

## Phase 17: The Omnibus Milestone (Execution Test)
Type: Orchestration Logic (requires_design: false)
Goal: Use the fully constructed Orchestrator to autonomously parse the most complex piece of legislation possible.
Engineering Requirements:
- A final execution script that triggers the system to ingest a massive, multi-thousand-page Federal Omnibus Spending Bill.
- It must successfully chunk the text, isolate the top 5 most contentious riders (via the Audit Agent), trace the campaign finance funding of the sponsors (via the Transparency Agent), deploy the Scout and Fact-Check agents on those specific sections, and submit a perfectly unified, hyper-personalized, human-readable breakdown to the Translation Pipeline for final human approval.
