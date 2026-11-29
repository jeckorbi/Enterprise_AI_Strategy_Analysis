Act as my enterprise AI strategy advisor, research lead and solution architect.

Read the Markdown strategy context and the accompanying interactive HTML dashboard in full.

Treat these files as version 0.1 of our Enterprise AI Capability & Entitlement Framework (ACE).

I want to continue developing this as a comprehensive, research-backed enterprise AI strategy and interactive decision-support platform for banking.

First, critically evaluate the existing framework, identify gaps and inconsistencies, and propose improvements. Preserve the distinction between harness capabilities, employee personas, task requirements, execution authority and governance.

Do not immediately rewrite the framework or application. Present your assessment and proposed development roadmap first. Clearly distinguish externally validated research from our own strategic hypotheses.
---

## v0.2 brief: C-level dashboard redesign (next phase)

The v0.1 dashboard is too long and text-heavy. Rebuild it as a **one-screen executive dashboard**.

**Layout**
- Fits a 1440×900 laptop screen with little or no page scrolling.
- Left side rail for navigation, with one "view" per topic.
- KPI cards on top, then 2–4 visual panels.
- Details open on demand (hover, click or drawer), not as long text.

**Style**
- Dark, modern analytics look, as in the reference shots: rounded cards, subtle borders, one accent colour plus status colours.
- Short labels and numbers, not paragraphs.
- Every panel answers one executive question in its title, for example "Where are we exposed?".

**Views and visuals: each one answers one executive question from existing data**

Merge the 10 v0.1 sections into 5 views. `D.x` = data object in the HTML; § = section in the context `.md`.
If a visual cannot be fed from this data, drop it rather than invent numbers.

| View | Executive question (panel title) | Visual | Data source | Takeaway it must show |
|---|---|---|---|---|
| 1 Overview | "What is ACE and where do we stand?" | 4 KPI cards: 28 tasks, 5 personas, 8 platforms, H2–H3 gap | counts of `D.tasks`, `D.personas`, `D.tools`; §6.1 | One framework, one main gap to close |
| 1 Overview | "What needs a decision now?" | Attention panel (like "Delay alerts"): 3–5 items | §12 open decisions | Unknown tool catalogue and unvalidated defaults block a policy |
| 2 Capability | "What can each type of AI tool actually do?" | Capability ladder H0→H5, 1 line each, click for detail | `D.profiles`, `D.capabilities` | Tools differ by capability, not by how "smart" they are |
| 2 Capability | "Where are we covered, where is the gap?" | Heat strip: platform × H0–H5 (strong/partial/none) | `D.tools`; §6 | Existing non-developer tools stop at partial H3; only developer tools are strong there → evaluate a candidate (e.g. Cowork) before building |
| 3 People & tasks | "Who should get which capability by default?" | Persona ceiling bars (P1→H1 … P5→H5) | `D.personas` | Entitlement follows usage pattern, not seniority |
| 3 People & tasks | "Which business tasks sit where?" | Bubble/strip: tasks by H level, coloured by domain | `D.tasks` | Demand spans all levels; H3 is the largest group (7 of 28), so the H3 gap matters |
| 4 Governance | "Can high capability be safe?" | H × A grid (Standard/Conditional/Formal/Outside) | `D.policy`, `D.auth`; §7.1 | Rich capability is fine when authority stays low |
| 4 Governance | "Would this request be allowed?" | Interactive verdict: pick persona, task, data class → verdict + 2–3 reasons | existing `assessValues()` logic | Decisions are rule-based and explainable |
| 5 Plan | "What happens in the next 90 days?" | 3-phase timeline with exit criteria | §10 roadmap table | Pilot, measure, then decide platform, not buy first |
| 5 Plan | "How will we know it works?" | Benchmark weights as a small bar list | `D.weights`; §9 KPIs | Measure accepted outcomes, not seat counts |

Sources (`D.sources`) and the target architecture (§8) go into a details drawer or footer, not a main panel.

**Rules**
- Keep the existing data model and logic, and reuse the data objects in the HTML.
- Single self-contained HTML file. No external CDN unless approved; inline SVG or CSS charts are fine.
- Keep the distinction between research-validated facts and our own hypotheses (badge or legend).
- Values are illustrative or qualitative. Label scores as "indicative", not as measured data.
- Present a layout sketch (views + panels per view) for approval before coding.
