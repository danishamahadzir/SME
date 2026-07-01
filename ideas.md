# SME Smart Factory Onboarding Kit — Design Ideas

## Three Stylistic Approaches

### Approach 1: Industrial Precision
**Theme Name:** Steel & Signal  
**Very Brief Intro:** Dark steel-grey backgrounds with amber/orange accent signals — evoking the factory floor aesthetic of precision machinery and warning lights. Structured, data-dense, authoritative.  
**Probability:** 0.07

### Approach 2: Clean Command Centre
**Theme Name:** Operations Bridge  
**Very Brief Intro:** Crisp white and slate backgrounds with deep teal and lime-green accents — the aesthetic of a modern operations control room. Confident, professional, approachable for non-technical factory managers.  
**Probability:** 0.06

### Approach 3: Malaysian Industrial Growth
**Theme Name:** NIMP Blueprint
**Very Brief Intro:** Deep navy blue with warm gold and green accents — referencing Malaysia's national industrial identity (NIMP 2030 branding) while feeling modern and forward-looking. Trustworthy, governmental-grade, yet energetic.  
**Probability:** 0.09

---

## Chosen Approach: Operations Bridge (Approach 2)

**Design Movement:** Modern Industrial SaaS — the visual language of enterprise operations software (think Grafana, Datadog, or Siemens MindSphere) adapted for SME accessibility.

**Core Principles:**
1. **Clarity over decoration** — every element earns its place by communicating data or guiding action
2. **Progressive disclosure** — complex tools reveal complexity only when needed; default views are simple
3. **Trust through structure** — consistent grid, clear hierarchy, and predictable interactions build confidence
4. **Malaysian context** — BM terminology, local grant references, and culturally resonant imagery

**Color Philosophy:**
- Primary: Deep slate `#1E293B` — authority, precision, industrial weight
- Accent: Teal `#0D9488` — action, progress, technology (ownable brand color)
- Success: Emerald `#10B981` — good OEE, passing thresholds
- Warning: Amber `#F59E0B` — risk zones, attention needed
- Danger: Rose `#F43F5E` — critical failures, escalation
- Background: Off-white `#F8FAFC` — clean, airy, professional
- Emotional intent: Confidence and competence — a factory manager should feel equipped, not overwhelmed

**Layout Paradigm:**
- Persistent left sidebar navigation (icon + label) for the 6 main modules
- Content area uses a split-panel approach: input/configuration on left, results/output on right
- Dashboard-style cards with subtle shadows and colored left-border accents for status indication
- Asymmetric hero section with diagonal cut and factory imagery

**Signature Elements:**
1. **Status pill badges** — color-coded readiness tiers and risk levels throughout the UI
2. **Progress arc gauges** — circular OEE and score displays instead of flat bars
3. **Step-by-step wizard flows** — multi-step forms with progress indicators for assessments

**Interaction Philosophy:**
- Every input produces immediate visual feedback (live OEE calculation as numbers are typed)
- Results animate in with a brief cascade — data feels "computed", not static
- Hover states reveal additional context (tooltips explaining Lean terms)
- Error states are instructive, not punitive

**Animation:**
- Entrance: `opacity: 0 → 1` + `translateY(8px → 0)` at 200ms ease-out for cards
- Number counters animate from 0 to final value on result reveal (300ms)
- Sidebar transitions: 150ms ease-out
- Progress bars fill with 400ms ease-out on mount
- Reduced motion: all animations disabled via `prefers-reduced-motion`

**Typography System:**
- Display/Headings: `Space Grotesk` — geometric, technical, modern (not Inter)
- Body/Labels: `DM Sans` — readable, friendly, works at small sizes
- Monospace/Data: `JetBrains Mono` — for OEE numbers, machine IDs, codes
- Scale: 12/14/16/20/24/32/40px with 1.5 line-height for body

**Brand Essence:**
"The factory manager's digital co-pilot for Malaysia's Industry 4.0 journey" — for SME plant managers who need practical tools, not consulting jargon. Empowering, precise, local.

**Brand Voice:**
- Headlines: Direct, action-oriented, specific to manufacturing context
  - Example: "Tahu di mana kilang anda berdiri. Tingkatkan OEE anda hari ini."
  - Example: "From 62% to 80% OEE — your 90-day roadmap starts here."
- CTAs: Verb-first, outcome-focused: "Calculate My OEE", "Check Grant Eligibility", "Start Assessment"
- Microcopy: Plain language, avoids jargon — "How many minutes was the machine stopped?" not "Enter total downtime in minutes"
- Banned phrases: "Welcome to our platform", "Get started today", "Leverage synergies"

**Wordmark & Logo:**
- A bold hexagonal gear symbol with a diagonal data-line cutting through it — representing the intersection of manufacturing (gear) and digital intelligence (data signal). No text in the mark.
- Color: Teal on white, white on dark backgrounds.

**Signature Brand Color:** Teal `#0D9488` — industrial yet digital, distinctive in the manufacturing software space.
