# MS3 — Defining a Solution: Problem, Solution, Empathy Maps, and Personas

---

## 1. Brainstorming Process

### 1.1 Individual Brainwriting and Idea Consolidation
Before narrowing down to a shortlist, the team used **Individual Brainwriting followed by Group Consolidation**: each of the four team members independently wrote down rough ideas addressing the pain points found in Interview 3 (Smart Food Management) and Interview 4 (Oferta Gastronómica), and the main decision point identified in the Journey Map, before meeting as a group to cluster overlapping ideas into a shortlist.
Each raw idea already considered a possible **smart feature** — an intelligent or contextual capability (recognition, notification, live data, or automated comparison) that could make the idea meaningfully better than a plain checklist or directory.
|Team member | Raw idea | Interview / Journey Map evidence it responds to | Smart feature considered|
|--- | --- | --- | ---|
Carlos | Warn me before groceries expire | Daniel (Interview 3): "two eggs are about to go bad... I haven't touched them in two weeks" | Automatic expiration tracking from a scanned receipt/barcode/photo, with push reminders
Carlos | Suggest something to cook with what I already have | Daniel (Interview 3): the 5–10 minute cooking threshold and the recurring waste cycle | Recipe suggestions filtered by available ingredients *and* available prep time
Natalia | Show whether walking to a restaurant is actually worth it vs. ordering delivery | Juan (Interview 3): "I think delivery involves much more stress than it should"; compares walking cost/time to delivery cost | A simple time/cost comparison between the two options, calculated automatically
Natalia | Stop paying for delivery memberships just to get decent service | Juan (Interview 3): Rappi membership frustration | Delivery bypass — surfacing nearby walkable alternatives instead of defaulting to delivery apps
Juan Pablo | Live, always-current restaurant menus and prices | Interview 4: "it has always been in person: go there and ask for the menu" | Centralized, regularly-updated restaurant profiles instead of having to visit in person
Juan Pablo | Let students rate portion, taste, and price-fairness | Interview 4: "paid for papas that were bastante costoso... y estaban saladas" | Crowd-sourced, structured post-meal ratings feeding into future recommendations
Daniel | One screen that just tells me: cook, walk, or order | Journey Map's central decision point (comparing time, groceries, cost, and external options) | A single comparison engine that scores all three alternatives at once
Daniel | Combine what's about to expire with what's nearby and convenient right now | Journey Map + both interviews | Contextual recommendation that cross-references expiring inventory with real-time restaurant data
**Consolidation:** When the group compared notes, it became clear that several raw ideas were solving *fragments* of the same underlying decision from the Journey Map rather than four unrelated problems. The team grouped them into five shortlisted concepts for the next step (Dot Voting):
* **Expiration Reminder App** — from the expiration-tracking idea alone.
* **Recipe Recommendation App** — from the ingredient/time-based recipe idea alone.
* **University Restaurant Guide** — from the live-menu and rating ideas.
* **Food Inventory Manager** — a broader version of the expiration tracker, including manual/scanned registration.
* **CampusMeal – Smart Meal Decision Assistant** — the idea that combined the comparison engine with inventory, recipes, and restaurant data into a single decision-support flow, instead of shipping four separate narrow apps.
This consolidated shortlist is what the team then evaluated against the selection criteria below and voted on using Dot Voting.
---

### 1.2 Dot Voting

After discussing the alternatives using the selection criteria, the team used Dot Voting as the final convergence technique.
The team consists of four members. Each member received three votes, which could be distributed among the alternatives they considered most promising. This resulted in a total of 12 votes. While voting, team members considered the previously defined criteria:

* Research evidence.
* User impact.
* Feasibility.
* Problem coverage.
* Smart feature potential.

<img width="400" height="800" alt="WhatsApp Image 2026-08-21 at 4 32 43 PM" src="https://github.com/user-attachments/assets/cb843f85-0a6d-4c73-8b91-43c530c6427d" />

The voting showed that CampusMeal - Smart Meal Decision Assistant received the strongest support, with votes from all four team members.

The results were:

* **CampusMeal - Smart Meal Decision Assistant:** 4 votes
* **University Restaurant Guide:** 3 votes
* **Food Inventory Manager:** 2 votes
* **Recipe Recommendation App:** 2 votes
* **Expiration Reminder App:** 1 vote

The University Restaurant Guide also received considerable support because the interviews showed uncertainty around restaurant prices, menus, portions, and quality.

The Food Inventory Manager and Recipe Recommendation App addressed important findings related to food waste and preparation effort.

However, these alternatives focused on individual parts of the problem.

CampusMeal was preferred because it could combine several of these ideas while still focusing on one central user decision.

---

## 2. Problem Description and Decision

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

### Empathy Map 1 — "The Home Food Manager" (based on Daniel, Interview 3: Smart Food Management)

**Source:** [Link to MS2 interview](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint1/wiki/MS2#33-interview-3---smart-food-management)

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

**Source:** [Link to MS2](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint1/wiki/MS2)

[Empathy Map 2](https://drive.google.com/file/d/15JdYA1Yj6Gkg65EBRHRDU5tOz8NlOkEI/view?usp=drive_link)

- *1. WHO:* A university student who usually brings food from home but occasionally buys lunch near the university. When buying food, they prioritize healthy, reasonably home-style meals and judge options mainly through price and quality. They normally reserve at least one hour for lunch, often eat alone, and may know few nearby restaurants at first, learning about them through trial and classmates.

- *2. GOAL (what do they need to DO):* Decide whether to eat the food they brought or buy a nearby meal. Find a suitable restaurant before spending time walking there, check current menus and prices, and judge healthiness, quality, portion, and value. They also need to discover new options without depending only on chance or trial-and-error and adapt when semester price increases make a familiar place poor value. Success means getting a healthy, satisfying meal at an acceptable price, with confidence before paying.

- *3. What do they SEE:* Nearby restaurant façades, where during early semesters the first visible option may become the first restaurant they try. Menus and prices are usually available only after reaching the restaurant and asking in person. They see classmates pointing out additional places nearby and notice prices changing when a new semester begins. The real portion size, taste, and quality usually become visible only after the meal has already been purchased.

- *4. What do they SAY:* Key statements that describe their decision-making process —
  > "I usually bring my food."

  > "The two main variables I consider are price and quality."

  > "It has always been in person: go there and ask for the menu."

  > "It starts to be expensive for what they offer."

  > "If it is healthy, balanced, fresh, and tastes good, I am willing to pay."

- *5. What do they DO:* Usually brings lunch from home and buys food near the university only occasionally. Sets aside at least one hour for lunch, so service speed is usually secondary. During early semesters, tries the first restaurant found and gradually learns other options from classmates. Walks to restaurants and asks for the menu in person. Compares price and quality before choosing and stops returning when a price increase no longer feels justified. Tries unfamiliar places to discover them, then evaluates taste, portion, freshness, and value after eating.

- *6. What do they HEAR:* Classmates recommending alternatives nearby: "Look, there is this other place..." Restaurant staff explaining the current menu and prices in person. Word-of-mouth gradually expands the set of restaurants the student knows, while peer recommendations provide a practical reference when the area or a restaurant is unfamiliar.

- *7. THINK & FEEL:*
  - *Pains:* Uncertainty about unfamiliar restaurants because taste, portion, and value are unknown before paying. Frustration when a familiar restaurant raises prices enough to weaken the price-quality relationship. Disappointment after paying for a small, overly salty, expensive meal. Current menu information often arrives too late, after reaching the restaurant.
  - *Gains:* Wants confidence that the meal will justify its price before walking to the restaurant or paying. Wants healthy, fresh, balanced food that fits the budget. Wants current menu and price information when choosing. Wants reliable ways to discover alternatives when a usual place changes or an unfamiliar option feels risky.

---

### Empathy Map 3 — "The Independent Convenience Planner"

**Based on Juan, Interview 3: Smart Food Management**
**Source:** [Link to MS2 interview](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint1/wiki/MS2#33-interview-3---smart-food-management)

[Empathy Map 3](https://uniandes-my.sharepoint.com/:b:/g/personal/n_espitiam_uniandes_edu_co/IQAC7VRCFIlORr0Md_pP1TpPARIYCo-B8w1CR0rxY3wXh0w?e=y1obVm)

### 1. WHO are we empathizing with?

Juan is a university student who lives alone near the university and manages his food decisions independently. Unlike students who regularly prepare their main meals at home, Juan usually eats his main meals outside and only occasionally orders delivery. His grocery shopping is mainly focused on smaller foods such as fruit, nuts, snacks, coffee, and similar products that help him throughout the day.

---

### 2. What do they need to DO? (Goal)

* Decide efficiently where and how to obtain a meal.
* Find convenient food options near the university or his home.
* Avoid unnecessary stress when ordering food.
* Balance convenience, price, and the effort required to obtain a meal.
* Maintain control over the amount of groceries he purchases.
* Consume perishable food before it expires.
* Prioritize food according to how quickly it needs to be consumed.
* Avoid buying more food than he can realistically use.

---

### 3. What do they SEE?

* Nearby restaurants around his home and the university.
* Delivery applications as an alternative to physically going to restaurants.
* Small quantities of groceries such as fruit, nuts, snacks, and coffee.
* Walking or transportation as realistic alternatives to ordering delivery.
* Perishable foods that need to be consumed before other products.
* His own food inventory, which is easier to manage because he lives alone.

---

### 4. What do they SAY?

Key statements that describe Juan's experience:

> "Generally, I buy a lot of fruit, nuts, snacks, coffee, and things like that."

> "I generally order maybe two deliveries a month."

> "I feel that there aren't good applications, or they don't really do their job well."

> "I think delivery involves much more stress than it should."

> "In the case of Rappi, you have to pay memberships to get a decent service."

> "The fruits I always finish long before they start getting too ripe or bad."

> "I try to make a mix to use first what expires faster."

---

### 5. What do they DO?

* Lives alone and manages his food independently.
* Shops approximately once per week.
* Buys relatively small quantities of groceries.
* Mainly purchases fruit, nuts, snacks, coffee, and similar products.
* Usually obtains his main meals outside rather than preparing them at home.
* Orders delivery only occasionally, approximately twice per month.
* Prefers walking or traveling to nearby restaurants instead of relying heavily on delivery applications.
* Evaluates whether going to a restaurant may cost approximately the same as ordering delivery.
* Finishes perishable products before they spoil.
* Prioritizes food that expires sooner.
* Adjusts the amount he buys according to his personal consumption habits.

---

### 6. What do they HEAR?

This aspect was **not directly explored during the interview**.

Juan did not mention recommendations from friends, classmates, family members, social media, restaurant advertisements, or online reviews as important influences on his food decisions.

---

### 7. What do they THINK and FEEL?

#### Pains — fears, frustrations, anxieties

* Delivery applications create more stress than he believes they should.
* Paying for memberships just to obtain an acceptable level of service feels unnecessary.
* Delivery fees and additional costs can reduce the perceived value of ordering.
* Comparing delivery with physically going to a restaurant may require unnecessary effort.
* He may prefer avoiding services that add complexity instead of making the meal process easier.

#### Gains — wants, needs, hopes

* Wants convenient access to meals without unnecessary friction.
* Wants to maintain control over his food spending.
* Wants to continue minimizing grocery waste.
* Benefits from knowing which food should be consumed first.
* Wants realistic nearby alternatives to delivery.
* Values being able to choose between eating outside, ordering, or using what he already has.
* Wants solutions that adapt to his existing habits rather than forcing him to completely change how he eats.

---

### Empathy Map 4 - The Hybrid Meal Decider

This empathy map represents a prospective university student whose meal decisions change according to variations in schedule, location, and available time. It is derived from the food-decision contexts identified in Interviews 3 and 4 and the Journey Map.

**Prepared by:** Carlos Poveda

**Evidence sources:**

- [Interview 3 - Smart Food Management](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint1/wiki/MS2#33-interview-3---smart-food-management)
- [Interview 4 - Food Options Around the University](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint1/wiki/MS2#34-interview-4---food-options-around-the-university)
- [Journey Map - From Available Food to the Final Meal Outcome](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint1/wiki/MS2#62-journey-map---from-available-food-to-the-final-meal-outcome)

#### Empathy Map Diagram

[View Empathy Map 4]([EmpathyMap4.pdf](https://github.com/user-attachments/files/31854578/EmpathyMap4.pdf))

#### 1. Who are we empathizing with?

The Hybrid Meal Decider is a university student with a changing academic schedule whose location and available meal time vary throughout the day.

When there is a long gap between activities, returning home and preparing food may be practical. During a short break on campus, eating at a nearby restaurant may be the most realistic option. After a late or demanding academic day, ordering food may become more convenient.

Unlike the other prospective users, the Hybrid Meal Decider's defining challenge is not specifically food waste, restaurant uncertainty, or delivery stress. The main challenge is that the best meal alternative changes according to the student's current schedule, location, and available time.

#### 2. What do they need to do?

- Decide which meal alternative best fits the current schedule and location.
- Determine whether there is enough time to return home and prepare food.
- Choose a nearby option when the available break is short.
- Adapt the meal decision when academic activities change unexpectedly.
- Avoid unnecessary travel during limited meal windows.
- Select the most practical alternative according to time, location, cost, and effort.

#### 3. What do they see?

- A university schedule with different gaps between classes and activities.
- Nearby restaurants when staying on campus.
- Food available at home when there is enough time to return.
- Delivery alternatives after late academic activities.
- Different travel times depending on the current location.
- Unexpected academic activities that may reduce the available meal time.

#### 4. What do they say?

- The amount of time available between activities affects where they can eat.
- A long break can make returning home practical.
- During a short break, an option close to campus is more convenient.
- After finishing late, ordering may be more practical than traveling elsewhere.
- The best meal option depends on the current location and schedule.

#### 5. What do they do?

- Checks the time available before the next academic activity.
- Considers the current location before choosing a meal alternative.
- Returns home and prepares food when the schedule allows it.
- Eats near campus during shorter breaks.
- Occasionally orders food after late or demanding academic days.
- Changes the original meal plan when academic activities take longer than expected.
- Compares time, travel effort, and cost before making the final decision.

#### 6. What do they hear?

- Classmates suggesting nearby places during breaks.
- Friends discussing where to eat between classes.
- Information about schedule changes or additional academic activities.
- Restaurant staff communicating available meal options.
- Delivery applications providing estimated delivery times.

The available interviews provide limited evidence about the influence of family members, advertisements, or social media on this specific decision context.

#### 7. What do they think and feel?

##### Thinks

- Do I have enough time to go home?
- Can I eat somewhere nearby before my next activity?
- Would ordering save time today?
- Which alternative fits my current location and schedule?
- Will I have enough time to eat without being late?

##### Feels

- Pressured when the available meal window becomes shorter.
- Frustrated when a planned meal option no longer fits the schedule.
- Uncertain when several alternatives appear similarly convenient.
- Relieved when an appropriate option can be identified quickly.

##### Pains

- Changing schedules make meal planning difficult.
- The most practical meal option changes depending on location and available time.
- Unexpected academic activities can invalidate previous meal plans.
- Comparing alternatives can consume part of a short break.
- Unnecessary travel reduces the actual time available for eating.

##### Gains

- Quickly identify the best meal alternative for the current context.
- Adapt meal decisions to schedule changes.
- Reduce unnecessary travel and decision time.
- Compare home, campus, and delivery alternatives according to the current situation.
- Make meal decisions without risking being late for the next activity.

---

## 5. Personas 

### Persona 1 — The Independent Meal Planner

This persona was derived from **Empathy Map 3** and the findings collected during **Interview 3 — Smart Food Management**.

The persona represents a university student who lives independently near campus and usually obtains their main meals outside rather than cooking at home. They manage small grocery purchases carefully, rarely waste food, and value convenience when deciding where and how to eat.

Their main goals are to **find convenient meal options with minimal effort**, **maintain control over food spending**, and **avoid unnecessary food waste**. At the same time, delivery applications can introduce additional stress, fees, and friction, which may make walking to a nearby restaurant more attractive.

This persona complements the other food-related prospective users by representing a student who already manages groceries efficiently but still needs support when comparing nearby restaurants, delivery alternatives, cost, travel effort, and convenience.

### Persona Diagram

* [Persona file](https://drive.google.com/file/d/1vGQc_7r52Hq_EgYqLWZvKdXXnW-5tSZm/view?usp=sharing)


<img width="1522" height="1637" alt="image" src="https://github.com/user-attachments/assets/3db115eb-5ea2-427f-9e05-234c98cd5582" />

### Persona 2 — The Time-Constrained Food Manager

This persona was derived from Empathy Map 1 and Interview 3 — Smart Food Management.

Mateo represents a university student who lives off-campus with roommates and independently manages his groceries and meals. His food decisions are strongly affected by limited time and preparation effort.

His main goals are to decide quickly what to eat, use groceries before they spoil, reduce food waste, and maintain convenience. However, he frequently forgets perishable products, considers cooking too time-consuming, and may choose prepared food even when it costs more.

His principal needs include receiving expiration reminders, identifying food that should be consumed soon, and finding meals that require minimal preparation time.

### Persona Diagram

<img width="1522" height="1636" alt="PERSONA2 — Time-Constrained Food Manager drawio" src="https://github.com/user-attachments/assets/31b34255-949f-453d-be25-92ed067e4fa3" />

---
### Persona 3 — The Quality-Conscious Campus Diner

This persona was derived from **Empathy Map 2** and the findings collected during **Interview 4 — Oferta Gastronómica**.

The persona represents a university student who usually brings food from home but occasionally has to decide where to eat near campus, within the roughly one-hour window they set aside for lunch. Unlike Persona 1 and Persona 2, whose central challenge is managing groceries and cooking at home, this persona's central challenge happens after leaving home: judging unfamiliar or changing restaurants without reliable, up-to-date information on menus, prices, portions, and quality.

Their main goals are to make **confident meal choices near campus** and get **real value for quality food** — they need to know menus and prices before walking somewhere, and to trust a restaurant's quality before paying, since a bad choice wastes both their limited lunch time and their money. Price increases at the start of each semester, long lines at the places that are actually worth it, and the lack of any centralized way to discover or compare nearby restaurants beyond trial-and-error and classmates' word of mouth, are their main sources of friction.

This persona complements Persona 1 and Persona 2 by representing the "eating near campus" side of the decision — where the other two personas already manage groceries and cooking at home in different ways, this persona needs support specifically when comparing nearby restaurants by price, quality, and value before committing time and money to them.

### Persona Diagram
* [Persona file](https://uniandes-my.sharepoint.com/:u:/g/personal/d_vargasl2_uniandes_edu_co/IQCJoJkgvbY3S7i1K8CQXBYbATwBvBoQy4hnkYQ6yGKloyU?e=LQK2HT)
<img width="1522" height="1637" alt="Persona 3" src="https://github.com/user-attachments/assets/ba50cbc4-7aca-4c8d-b0b2-db58e0b01a86" />



