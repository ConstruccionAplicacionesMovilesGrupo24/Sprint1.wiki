# MS3 — Defining a Solution: Problem, Solution, Empathy Maps, and Personas

> Wiki page skeleton for the MS3 deliverable (ISIS-3510, deadline Aug 22, 2026 – 5:00am GMT-5). Paste this directly into a new **MS3** page in your GitHub Wiki repo — the course only accepts GitHub Wiki Markdown, not PDF/Word/Docs. Sections marked `> TODO` still need to be written; everything else below is ready to use.

---

## 1. Brainstorming Process

> TODO — Describe the brainstorming process that followed MS2-C3: what smart features you explored, how they connect back to the situations/journey maps/interviews, and include evidence (screenshots of the brainstorming board, sticky notes, Miro/FigJam session, etc.).

---

## 2. Problem Description and Decision

> TODO — Explain, using a convergence/divergence technique from class (e.g., dot voting, affinity diagram, How-Now-Wow), how you narrowed the brainstormed ideas down to CampusMeal. A draft rationale you already wrote is below — expand it with the actual technique used and any voting/scoring evidence.

**Why CampusMeal was selected:**

CampusMeal was selected because Interviews 3 and 4 revealed a common problem: students struggle to decide between using food they already have and buying a prepared meal. Interview 3 showed that limited time, forgotten expiration dates, and convenience can lead to food waste and unnecessary spending. Interview 4 showed that restaurant decisions are also difficult because students often lack updated information about prices, menus, portions, and quality before making a purchase.

The What-How-Why situations and Journey Map confirmed that the key decision occurs when students compare preparation time, available groceries, cost, and external food options. The brainstorming process proposed features such as expiration tracking, recipe suggestions, menu and price information, cost comparisons, and reliable reviews.

CampusMeal combines these ideas into a mobile solution that helps students compare their available food with nearby meal alternatives, supporting faster decisions, lower spending, reduced food waste, and more confidence when choosing where or what to eat. Its simple decision flow also makes it suitable for a low-fidelity mobile prototype.

---

## 3. Solution Description

### Selected Solution: CampusMeal — Smart Meal Decision Assistant

CampusMeal is a mobile application that helps university students decide whether to prepare food they already have or obtain a meal near the university. The application brings together the information required at the main decision point identified in the Journey Map: available time, food stored at home, upcoming expiration dates, preparation effort, nearby restaurants, current menus, prices, and expected quality.

The application would provide four connected functions:

- **Food inventory and expiration tracking:** Students can register groceries manually or by scanning a receipt, barcode, or photograph. The application highlights food that should be consumed soon and sends timely reminders before it spoils.
- **Quick meal suggestions:** CampusMeal recommends simple meals based on available ingredients and the student's available preparation time, including options that can be completed within a 5–10 minute threshold.
- **Nearby university food guide:** Students can explore nearby restaurants before walking to them and consult updated menus, prices, opening information, food style, portion references, and dietary characteristics.
- **Decision comparison:** The main screen compares realistic alternatives such as "prepare with what I have," "walk to a nearby restaurant," or "order food." The comparison considers preparation or travel time, estimated cost, ingredients close to expiration, and student-reported quality.

After eating, the user can record a short structured evaluation of portion size, taste, freshness, waiting time, and price-quality value. This information improves future recommendations and helps other students evaluate unfamiliar restaurants.

*(Note: keep this section scoped to the solution description only. The Low-Fidelity Prototype write-up — screens, user flow, relationship with research — belongs to a later milestone's wiki page, not MS3; move it there when you get to it.)*

---

## 4. Empathy Maps

> Reminder from the rubric: teams of 6 and 5 submit at least 5 empathy maps, teams of 4 at least 4, and teams of 3 at least 3. The two below cover the two interview themes (home food management and campus restaurant decisions) — add more if your team size requires it.

### Empathy Map 1 — "The Home Food Manager" (based on Daniel, Interview 3: Smart Food Management)

**Source:** [Link to MS2 intervew](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint1/wiki/MS2#33-interview-3---smart-food-management)

[Empathy Map 1](https://uniandes-my.sharepoint.com/:b:/g/personal/d_vargasl2_uniandes_edu_co/IQAH1h9GDJFKRI9beKAqVVlfAXabzDSYa-Hd7XOtoaeYC84?e=ztBKm6)

**1. WHO are we empathizing with?**
Daniel is a university student who lives off-campus with three roommates. Each roommate manages their own food completely independently — Daniel has his own dedicated fridge, not a shared one. He is the sole person responsible for buying and managing his own food, with no one else sharing that load or checking in on it.

**2. What do they need to DO? (Goal)**
- Decide, in the moment he's hungry, whether to cook with what he already has or spend money to get food elsewhere — a decision that repeats several times a week.
- Notice which food is about to spoil *before* it does, since he currently forgets about it until it's too late.
- Get to a meal within a short personal effort window — he applies an informal "5–10 minute" threshold for how long he's willing to cook.
- Success = eating something quickly, spending only what he intended to, and not later discovering food he paid for has gone to waste.

**3. What do they SEE?**
- His own fridge holding items that have sat untouched for about two weeks (two eggs about to spoil, several vegetables).
- His roommates each handling their food completely separately — no shared visibility into what anyone has or what's about to expire.
- Recipes he looks up occasionally when he has time, often complemented with ChatGPT.
- *Not covered in the interview:* what he sees in terms of nearby restaurant menus, prices, or offers — a gap worth validating with follow-up questions.

**4. What do they SAY?**
- "There's an invisible barrier for me — if something takes too long to make, I just don't do it."
- "More than half of what I buy can easily go bad."
- Asked if he'd rather spend extra money for the comfort of not cooking: **"Definitely, definitely."**
- "Two eggs are about to go bad — they've been sitting there for about two weeks and I haven't touched them."

**5. What do they DO?**
- Buys groceries irregularly, roughly every week and a half depending on the point in the semester — and this semester he hasn't grocery-shopped at all.
- Lets perishables (eggs, vegetables) sit until they spoil instead of using them in time.
- When he has time: looks up a recipe and complements it with ChatGPT.
- When he doesn't: makes something very simple — a side of vegetables plus a protein, cooked in the air fryer.
- Chooses to spend extra money on convenience (eating out) instead of cooking when time-pressured, even when it isn't actually cheaper or faster.
- Eventually stops buying groceries mid-semester after recognizing the pattern isn't working for him.

**6. What do they HEAR?**
- Not directly addressed in the interview — Daniel doesn't mention advice or comments from roommates, friends, or media about food management. Worth probing in a follow-up interview.
- Lightly inferable from context: each roommate "just has their own fridge," reinforcing that food management is treated as an individual, unsupervised responsibility in his household — nobody checks in on anyone else's food.

**7. What do they THINK and FEEL?**

*Pains (fears, frustrations, anxieties)*
- Frustration and mild guilt about wasting more than half of what he buys.
- Feels stuck in a cycle he recognizes but hasn't managed to break.
- Time pressure feels like a hard wall: anything estimated at more than 5–10 minutes gets skipped, even when the paid alternative costs about the same in time or money.

*Gains (wants, needs, hopes)*
- Wants a fast, low-effort way to decide what to eat without having to think it through from scratch.
- Wants to stop losing money on groceries he never gets to use.
- Wants convenience without the guilt of waste — something that works *with* his real time constraints instead of assuming he'll change them.

---

### Empathy Map 2 — "The Campus Restaurant Decider" (based on Interview 4: Oferta Gastronómica)

> TODO 

---

## 5. Personas 

> Reminder from the rubric: teams of 6 submit at least 3 personas; teams of 5, 4, and 3 submit at least 2. Use the course's Persona template (`Sprint 1/MS3/Persona Template.html`) — basic info, demographics, and goals — once both empathy maps are finalized, since each persona should be a synthesis of one or more empathy maps.

> TODO — not started yet. Suggested next step: turn Empathy Map 1 (Daniel) into Persona 1, and Empathy Map 2 into Persona 2, using the course template's three fields (Basic information, Demographics, Goals).
