# Sprint 1 - Solution Context and Design
 
This page consolidates the required Sprint 1 wiki deliverables developed across MS2-MS4
 
**Supporting research and design process:** [MS2 - Design Thinking Process Practice](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint1/wiki/MS2)
 
---
 
## 1. Selected Problem, Proposed Solution, Revenue Model, and Value Proposition
 
### 1.1 Selected Problem
 
University students often struggle to decide what and where to eat during the day because they have limited time and incomplete information about nearby food options. Restaurant menus, prices, portion sizes, and food quality are hard to compare in advance, while food at home may expire and become waste. This uncertainty can increase decision time, unnecessary spending, and food waste.
 
**Why CampusMeal was selected:**
 
CampusMeal was selected because Interviews 3 and 4 revealed a common problem: students struggle to decide between using food they already have and buying a prepared meal. Interview 3 showed that limited time, forgotten expiration dates, and convenience can lead to food waste and unnecessary spending. Interview 4 showed that restaurant decisions are also difficult because students often lack updated information about prices, menus, portions, and quality before making a purchase.
 
The What-How-Why situations and Journey Map confirmed that the key decision occurs when students compare preparation time, available groceries, cost, and external food options. The brainstorming process proposed features such as expiration tracking, recipe suggestions, menu and price information, cost comparisons, and reliable reviews.
 
CampusMeal combines these ideas into a mobile solution that helps students compare their available food with nearby meal alternatives, supporting faster decisions, lower spending, reduced food waste, and more confidence when choosing where or what to eat. Its simple decision flow also makes it suitable for a low-fidelity mobile prototype.
 
---
 
### 1.2 Proposed Solution
 
#### Selected Solution: CampusMeal - Smart Meal Decision Assistant
 
CampusMeal is a mobile application that helps university students decide whether to prepare food they already have or obtain a meal near the university. The application brings together the information required at the main decision point identified in the Journey Map: available time, food stored at home, upcoming expiration dates, preparation effort, nearby restaurants, current menus, prices, and expected quality.
 
The application would provide four connected functions:
 
- **Food inventory and expiration tracking:** Students can register groceries manually or by scanning a receipt, barcode, or photograph. The application highlights food that should be consumed soon and sends timely reminders before it spoils.
- **Quick meal suggestions:** CampusMeal recommends simple meals based on available ingredients and the student's available preparation time, including options that can be completed within a 5-10 minute threshold.
- **Nearby university food guide:** Students can explore nearby restaurants before walking to them and consult updated menus, prices, opening information, food style, portion references, and dietary characteristics.
- **Decision comparison:** The main screen compares realistic alternatives such as "prepare with what I have," "walk to a nearby restaurant," or "order food." The comparison considers preparation or travel time, estimated cost, ingredients close to expiration, and student-reported quality.
After eating, the user can record a short structured evaluation of portion size, taste, freshness, waiting time, and price-quality value. This information improves future recommendations and helps other students evaluate unfamiliar restaurants.
 
---
 
### 1.3 Revenue Model and Business Model
 
#### Business Model
 
CampusMeal operates as a multi-sided digital platform that connects university students with restaurants and food providers located around campus. Students receive support for choosing among cooking with available ingredients, walking to a nearby restaurant, or ordering food. Restaurant partners receive a channel for publishing reliable information, reaching relevant customers, and understanding aggregated demand patterns.
 
The core student experience remains free. This approach reduces adoption barriers for a price-sensitive university population and helps the application build the activity required for useful reviews, recommendations, and demand insights. Restaurants may create a basic profile and maintain essential information such as their location, opening hours, menu items, prices, and availability. Paid partner services provide additional visibility, profile-management tools, promotional options and analytics.
 
The model creates the following value cycle:
 
1. Restaurants provide current menus, prices, opening hours, availability, and dietary information.
2. Students use this information to compare meal alternatives and contribute structured reviews after eating.
3. CampusMeal processes interactions and feedback to improve recommendations and generate anonymized and aggregated demand indicators.
4. Restaurant partners use these indicators to adjust menus, prices, schedules, and promotions.
5. Better information and greater restaurant participation increase the usefulness of CampusMeal for students.
| Participant | Value Received | Main Contribution |
|---|---|---|
| University students | Free meal comparisons, expiration reminders, quick recipes, updated restaurant information, and recommendations adapted to their time, budget, and preferences. | Inventory information, preferences, searches, selections, and structured restaurant reviews. |
| Restaurant partners | Greater visibility among nearby students, direct control over published information, promotional tools, and access to aggregated demand insights. | Updated menus, prices, availability, opening hours, and payments for optional services. |
| CampusMeal | Recurring partner revenue and the information required to improve the service. | Platform operation, recommendation tools, data processing, moderation, security, and partner support. |
| Universities or campus programs | Information that may support student well-being and food-waste initiatives. | Possible institutional partnerships, communication channels, and support for campus adoption. |
 
The principal activities include maintaining the mobile application and backend services, validating restaurant information, moderating reviews, improving the recommendation engine, supporting partner accounts, and protecting user data. The main costs include software development, cloud infrastructure, map and notification services, data storage, moderation, security, and restaurant onboarding.
 
#### Revenue Model
 
CampusMeal follows a freemium B2B model. Students use the essential application functions without payment, while participating restaurants pay for optional commercial and analytical services.
 
| Revenue Stream | Paying Customer | Paid Offering | Role in the Model |
|---|---|---|---|
| Restaurant partner subscription | Restaurants near the university | Verified profile, menu-management tools, update history, performance indicators, demand trends, and enhanced partner support. | Primary recurring revenue stream. |
| Sponsored promotions | Restaurant partners | Clearly labeled, time-limited offers displayed to students whose location, budget, and dietary filters match the promotion. | Secondary campaign-based revenue stream. |
| Aggregated analytics service | Restaurants or food-service groups | Dashboards and periodic reports about anonymized demand by campus zone, time range, meal category, and price range. | Higher-value B2B service connected to the Analytics Persona and business questions. |
| Institutional partnerships | Universities or student well-being and sustainability programs | Campus-level implementation, communication campaigns, and aggregate reports about adoption and food-waste outcomes. | Optional future revenue stream for expansion to additional campuses. |
 
Basic restaurant participation remains free because updated menus and prices are essential to the student experience. Paid plans provide additional management, visibility, promotion, and analytics capabilities. Prices and package limits must be validated through interviews with restaurant owners before implementation.
 
Sponsored content must be visibly identified and displayed separately from the organic recommendation ranking. Restaurant payments cannot override a student's budget, dietary restrictions, available time, or food-expiration priorities. Analytics products use aggregated and anonymized information, apply minimum group-size thresholds, and exclude individual consumption histories, precise movement traces, and identifiable personal profiles.
 
### 1.4 Value Proposition
 
#### Value Proposition Statement
 
For university students who need to decide what and where to eat under limited time and budget conditions, CampusMeal is a contextual meal-decision assistant that compares cooking with available ingredients, walking to a nearby restaurant, and ordering prepared food. It combines food inventory, expiration dates, preparation time, restaurant menus, prices, walking times, dietary preferences, and student reviews to recommend the most suitable option for the user's current situation.
 
CampusMeal helps students make faster and more informed meal decisions, reduce unnecessary spending, use groceries before they expire, and evaluate restaurants with greater confidence.
 
#### Value for Each Customer Segment
 
| Customer Segment | Current Difficulty | Value Provided by CampusMeal |
|---|---|---|
| Time-constrained students | They avoid cooking when preparation requires too much time and may spend money on prepared food while groceries remain unused. | Quick recipes based on available ingredients, preparation-time limits, and expiration priority. |
| Students who usually eat outside | They must compare walking, delivery, cost, and convenience using information from different applications or personal estimates. | A single comparison among cooking, walking to a restaurant, and ordering food. |
| Students exploring restaurants near campus | Menus, prices, portions, and food quality may remain unknown until they reach the restaurant or purchase the meal. | Updated restaurant information, walking times, dietary filters, and structured student reviews available before visiting. |
| Restaurant partners | They have limited access to current information about student demand, preferences, and price ranges. | Greater visibility, direct menu-management tools, promotions, and aggregated demand analytics. |
| Universities and campus programs | They may lack information about student food decisions and food-waste patterns. | Aggregated indicators that can support student well-being and sustainability initiatives. |
 
#### Main Benefits
 
- **Faster decisions:** Students evaluate realistic meal alternatives from one screen according to their available time and budget.
- **Reduced food waste:** Products close to expiration receive priority in reminders and meal recommendations.
- **Better spending control:** The application compares estimated costs before the student chooses an option.
- **Greater restaurant confidence:** Updated menus, prices, opening hours, and recent reviews reduce uncertainty before visiting or purchasing.
- **Context-aware recommendations:** Results adapt to location, time, dietary preferences, available ingredients, and previous choices.
- **Useful information for restaurants:** Aggregated demand patterns help partners make informed decisions about menus, prices, schedules, and promotions.
#### Differentiation
 
CampusMeal brings together capabilities that are usually distributed across inventory applications, recipe platforms, maps, restaurant directories, and delivery services. Its central feature is the contextual comparison of three immediate alternatives:
 
1. Prepare food already available.
2. Walk to a nearby restaurant.
3. Order prepared food.
The recommendation considers the complete decision context, including preparation effort, travel time, estimated cost, food-expiration risk, dietary preferences, and expected quality. Each recommendation also explains the factors that influenced its ranking, allowing the student to understand and evaluate the suggested option.
 
#### Research Support
 
The value proposition responds directly to the evidence collected during Interviews 3 and 4 and represented in the Journey Map:
 
- Limited preparation time can prevent students from using groceries they already purchased.
- Forgotten perishable products can produce food waste and unnecessary spending.
- Delivery applications may create stress through additional fees, memberships, and service friction.
- Restaurant menus and prices are frequently obtained only after visiting the establishment.
- Students evaluate restaurants mainly through price, quality, healthiness, freshness, and portion size.
- Unfamiliar restaurants involve uncertainty because their real value becomes clear after the purchase.
---
 
## 2. Problems-Alternatives-Solutions (PAS)
 
The team has four members; therefore, this deliverable must contain at least eight PAS hypotheses.
 
| # | Problem | Alternatives (how they solve it today) | Solution |
|---|---------|-------------------------------------------|----------|
| 1 | "Multiple times a week I have to decide whether to cook, walk to a restaurant, or order food, and I end up spending extra money on convenience even when it isn't actually cheaper or faster." | I decide on the spot, usually based on how tired or rushed I feel, without comparing the actual time and cost of each option. | A single comparison screen that scores the three alternatives (cook / walk / order) at once, based on prep or travel time, estimated cost, and ingredients close to expiration. |
| 2 | "The food that's about to expire at home and the restaurants that are nearby right now are two things I never think about together, even though they're both relevant to the same decision." | I manage my fridge and I discover restaurants as two completely separate, disconnected activities. | A contextual recommendation that cross-references soon-to-expire inventory with real-time nearby restaurant data, so the two are considered together. |
| 3 | "I often cannot know what a nearby restaurant is serving or how much it costs until I physically go there, which can waste part of my limited lunch break." | I walk to the restaurant and check the menu in person, ask someone who has eaten there recently, or rely on old photos and information found online. | A centralized restaurant feed with updated menus, prices, meal availability, and the time of the latest update, allowing students to evaluate an option before walking there. |
| 4 | "When I only have around an hour for lunch, choosing the wrong place can cost me too much time because I do not know how long it will take to get there, order, receive the food, and return." | I choose places that I already know, estimate the time from memory, or walk toward a restaurant and change my decision if it looks too crowded. | A time-aware meal recommendation that estimates the complete time required for each option, including walking, preparation or expected waiting time, and filters out alternatives that do not fit the user's available lunch window. |
| 5 | "Reviews and recommendations do not always help me because I cannot tell whether they are recent, trustworthy, or based on the same things I care about, such as price and food quality." | I ask friends, look at ratings on different apps, check social media, or repeatedly choose restaurants that I already know. | A student-focused review system that prioritizes recent feedback and lets users evaluate specific factors such as price, quality, portion size, healthiness, and waiting time, making recommendations easier to compare. |
| 6 | "I sometimes have food at home that I could use, but I forget what I have or when it will expire until it is too late and I end up throwing it away." | I try to remember what is in the fridge, occasionally check expiration dates manually, or notice ingredients only when I am about to cook. | A lightweight food inventory that tracks ingredients and expiration dates, sends alerts for items that should be used soon, and gives those ingredients priority when suggesting meals. |
| 7 | "Even when I know what ingredients I have at home, I may still buy food because figuring out what I can prepare quickly takes too much effort." | I improvise a familiar meal, search recipes manually using individual ingredients, prepare the easiest thing I remember, or decide to buy something instead. | A smart recipe generator that combines the user's available ingredients with their available preparation time and prioritizes simple meals that use ingredients close to expiration. |
| 8 | "I repeatedly spend time comparing similar food options because the information I find does not take into account my usual budget, preferred food quality, health preferences, and past choices." | I mentally compare the same factors each time, reuse restaurants that worked before, or search several apps until I find an acceptable option. | A personalized recommendation system that learns from previous decisions and lets the user set priorities such as budget, distance, quality, healthiness, preparation time, and home-style food, then ranks the available alternatives according to the current context. |
 
---
 
## 3. Context Canvas
 
[Canvas file](https://drive.google.com/file/d/1lYZ0Yo0SPaxOVtlNF-7wFc0E_xXrMFoN/view?usp=sharing)
 
<a href="https://github.com/user-attachments/assets/1d738416-bfda-4a54-a4c8-aff3910afbb7" target="_blank">
  <img width="1600" height="884" alt="WhatsApp Image 2026-08-26 at 9 16 04 AM" src="https://github.com/user-attachments/assets/1d738416-bfda-4a54-a4c8-aff3910afbb7" />
</a>
### Problem and Solution Statement
CampusMeal addresses the difficulty university students experience when deciding whether to prepare food they already have, walk to a nearby restaurant, or order a meal. Students often make this decision with limited time and fragmented information about their food inventory, expiration dates, restaurant menus, prices, time, and expected quality.
 
CampusMeal focuses on university students and provides a contextual meal-decision assistant intended to reduce food waste, unnecessary spending, uncertainty, and decision effort.
 
### Personas and Top Features
 
#### Time-Constrained Food Manager
 
Given that the user has limited preparation time, they want to receive quick meal suggestions using available ingredients so they can avoid unnecessary spending and food waste.  
**Interaction:** Tapping a recommendation and swiping through recipe alternatives.
 
#### Independent Meal Planner
 
Given that the user independently manages food and usually obtains meals outside, they want to compare nearby restaurants, delivery, and available food so they can select the most convenient option.  
**Interaction:** Setting time and budget filters and selecting an alternative.
 
#### Campus Restaurant Decider
 
Given that the user does not know all nearby food options, they want to review current menus, prices, walking times, and structured student ratings before visiting a restaurant.  
**Interaction:** Browsing a map, applying filters, and opening restaurant details.
 
#### Analytics Persona
 
The analytics persona needs to monitor application performance, feature adoption, recommendation effectiveness, food-waste outcomes, and aggregated demand patterns so that product and partnership decisions can be supported with evidence.  
**Interaction:** Reviewing dashboards, filtering reports, and comparing indicators.
 
### Environmental Conditions
 
CampusMeal may be used:
 
- During short breaks between classes.
- While walking through or around the university.
- In crowded or noisy environments.
- Under direct sunlight or low-light conditions.
- With limited or unstable internet connectivity.
- When the user has limited attention and needs a fast decision.
- At home while checking available food.
- Near restaurants while comparing alternatives.
### Other Applications
 
CampusMeal may interact with:
 
- A map application for location, distance, and walking routes.
- A camera application for barcode, receipt, or food-image capture.
- A notification service for expiration and meal reminders.
- A browser or external restaurant page when additional public information is required.
### Information Stored on the Device
 
- Authentication session information.
- User preferences and dietary restrictions.
- Cached food inventory and expiration warnings.
- Recently viewed restaurants and recommendations.
- Pending inventory updates created while offline.
- Cached menus and restaurant details.
- Notification preferences.
Sensitive information should be minimized and protected using platform-secure storage.
 
### Information Queried from the Device
 
- Approximate location, with permission.
- Current date and time.
- Camera input, with permission.
- Network-connectivity status.
- Device and operating-system version for telemetry.
- Notification permission and delivery status.
### Differentiation
 
CampusMeal differs from traditional recipe, inventory, restaurant, and delivery applications because it connects food already available at home with external meal alternatives in one contextual decision.
 
Instead of treating inventory management, recipes, restaurant discovery, and delivery as separate processes, CampusMeal compares them according to the user's available time, budget, preferences, location, and food-expiration risk.
 
### Backend Services
 
| Service | Purpose | Interface |
|---|---|---|
| Authentication and user-profile service | Manage accounts, preferences, consent, and dietary information. | REST API over HTTPS |
| Food-inventory service | Store products, quantities, expiration dates, and consumption outcomes. | REST API over HTTPS |
| Recommendation engine | Rank recipes, restaurants, and meal alternatives according to context. | REST API over HTTPS |
| Recipe catalog | Provide ingredients, preparation times, instructions, and dietary classifications. | REST API over HTTPS |
| Restaurant-information service | Provide restaurant locations, menus, prices, opening hours, and categories. | REST API over HTTPS |
| Map and travel-time service | Estimate walking distance and travel time. | Public map API or mobile SDK |
| Review and rating service | Store structured user evaluations of price, quality, portion, freshness, and waiting time. | REST API over HTTPS |
| Notification service | Deliver expiration and contextual meal reminders. | Push-notification API |
| Analytics service | Process telemetry, feature usage, recommendation outcomes, and anonymized demand patterns. | Event API and analytics dashboard |
| Image and barcode-processing service | Interpret receipts, barcodes, or photographs used for food registration. | REST or code API |
 
### Persona Constraints
 
- Limited time and attention.
- Different budgets and dietary needs.
- Users may reject complex food-registration processes.
- Privacy concerns regarding location, diet, and consumption behavior.
- Users may not consistently update their inventories.
### Application and Device Constraints
 
- Limited or unstable connectivity.
- Location and camera permissions may be denied.
- Menus and prices may become outdated.
- GPS and travel-time estimates may be inaccurate.
- Battery, storage, and network usage should remain limited.
- Cached data must clearly display its last update time.
- The interface must remain usable under outdoor lighting and time pressure.
### Backend Constraints
 
- Restaurant information may not be available through standardized APIs.
- Recommendation quality depends on complete and current data.
- Image and receipt recognition may produce incorrect results.
- Analytics data must be anonymized and access-controlled.
- External map and notification services may fail or impose usage limits.
- Partner information must be validated and updated regularly.
---
 
## 4. Personas
 
For a group of four, the required set is at least two prospective personas and one Analytics Persona.
 
### 4.1 Prospective Personas
 
#### Persona 1 - The Independent Meal Planner
 
This persona was derived from **Empathy Map 3** and the findings collected during **Interview 3 - Smart Food Management**.
 
The persona represents a university student who lives independently near campus and usually obtains their main meals outside rather than cooking at home. They manage small grocery purchases carefully, rarely waste food, and value convenience when deciding where and how to eat.
 
Their main goals are to **find convenient meal options with minimal effort**, **maintain control over food spending**, and **avoid unnecessary food waste**. At the same time, delivery applications can introduce additional stress, fees, and friction, which may make walking to a nearby restaurant more attractive.
 
This persona complements the other food-related prospective users by representing a student who already manages groceries efficiently but still needs support when comparing nearby restaurants, delivery alternatives, cost, travel effort, and convenience.
 
##### Persona Diagram
 
* [Persona file](https://drive.google.com/file/d/1vGQc_7r52Hq_EgYqLWZvKdXXnW-5tSZm/view?usp=sharing)
<a href="https://github.com/user-attachments/assets/3db115eb-5ea2-427f-9e05-234c98cd5582" target="_blank">
  <img width="1522" height="1637" alt="image" src="https://github.com/user-attachments/assets/3db115eb-5ea2-427f-9e05-234c98cd5582" />
</a>
#### Persona 2 The Time-Constrained Food Manager
This persona was derived from Empathy Map 1 and Interview 3 - Smart Food Management.
 
Mateo represents a university student who lives off-campus with roommates and independently manages his groceries and meals. His food decisions are strongly affected by limited time and preparation effort.
 
His main goals are to decide quickly what to eat, use groceries before they spoil, reduce food waste, and maintain convenience. However, he frequently forgets perishable products, considers cooking too time-consuming, and may choose prepared food even when it costs more.
 
His principal needs include receiving expiration reminders, identifying food that should be consumed soon, and finding meals that require minimal preparation time.
 
##### Persona Diagram
 
<a href="https://github.com/user-attachments/assets/31b34255-949f-453d-be25-92ed067e4fa3" target="_blank">
  <img width="1522" height="1636" alt="PERSONA2 - Time-Constrained Food Manager drawio" src="https://github.com/user-attachments/assets/31b34255-949f-453d-be25-92ed067e4fa3" />
</a>
---
#### Persona 3 The Quality-Conscious Campus Diner
This persona was derived from **Empathy Map 2** and the findings collected during **Interview 4 - Oferta GastronÃ³mica**.
 
The persona represents a university student who usually brings food from home but occasionally has to decide where to eat near campus, within the roughly one-hour window they set aside for lunch. Unlike Persona 1 and Persona 2, whose central challenge is managing groceries and cooking at home, this persona's central challenge happens after leaving home: judging unfamiliar or changing restaurants without reliable, up-to-date information on menus, prices, portions, and quality.
 
Their main goals are to make **confident meal choices near campus** and get **real value for quality food** - they need to know menus and prices before walking somewhere, and to trust a restaurant's quality before paying, since a bad choice wastes both their limited lunch time and their money. Price increases at the start of each semester, long lines at the places that are actually worth it, and the lack of any centralized way to discover or compare nearby restaurants beyond trial-and-error and classmates' word of mouth, are their main sources of friction.
 
This persona complements Persona 1 and Persona 2 by representing the "eating near campus" side of the decision - where the other two personas already manage groceries and cooking at home in different ways, this persona needs support specifically when comparing nearby restaurants by price, quality, and value before committing time and money to them.
 
##### Persona Diagram
* [Persona file](https://uniandes-my.sharepoint.com/:u:/g/personal/d_vargasl2_uniandes_edu_co/IQCJoJkgvbY3S7i1K8CQXBYbATwBvBoQy4hnkYQ6yGKloyU?e=LQK2HT)
<a href="https://github.com/user-attachments/assets/ba50cbc4-7aca-4c8d-b0b2-db58e0b01a86" target="_blank">
  <img width="1522" height="1637" alt="Persona 3" src="https://github.com/user-attachments/assets/ba50cbc4-7aca-4c8d-b0b2-db58e0b01a86" />
</a>
### 4.2 Analytics Persona
 
> **FALTA COMPLETAR - VER ISSUE [#18](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint1/issues/18)**
 
---
 
## 5. Empathy Maps
 
> **FALTA COMPLETAR - VER ISSUE [#19](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint1/issues/19)**
 
### Empathy Map 1 - "The Home Food Manager" (based on Daniel, Interview 3: Smart Food Management)
 
**Source:** [Link to MS2 interview](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint1/wiki/MS2#33-interview-3---smart-food-management)
 
[Empathy Map 1](https://uniandes-my.sharepoint.com/:b:/g/personal/d_vargasl2_uniandes_edu_co/IQAH1h9GDJFKRI9beKAqVVlfAXabzDSYa-Hd7XOtoaeYC84?e=ztBKm6)
 
**1. WHO are we empathizing with?**
Daniel is a university student who lives off-campus with three roommates. Each roommate manages their own food completely independently - Daniel has his own dedicated fridge, not a shared one. He is the sole person responsible for buying and managing his own food, with no one else sharing that load or checking in on it.
 
**2. What do they need to DO? (Goal)**
- Decide, in the moment he's hungry, whether to cook with what he already has or spend money to get food elsewhere - a decision that repeats several times a week.
- Notice which food is about to spoil *before* it does, since he currently forgets about it until it's too late.
- Get to a meal within a short personal effort window - he applies an informal "5-10 minute" threshold for how long he's willing to cook.
- Success = eating something quickly, spending only what he intended to, and not later discovering food he paid for has gone to waste.
**3. What do they SEE?**
- His own fridge holding items that have sat untouched for about two weeks (two eggs about to spoil, several vegetables).
- His roommates each handling their food completely separately - no shared visibility into what anyone has or what's about to expire.
- Recipes he looks up occasionally when he has time, often complemented with ChatGPT.
- *Not covered in the interview:* what he sees in terms of nearby restaurant menus, prices, or offers - a gap worth validating with follow-up questions.
**4. What do they SAY?**
- "There's an invisible barrier for me - if something takes too long to make, I just don't do it."
- "More than half of what I buy can easily go bad."
- Asked if he'd rather spend extra money for the comfort of not cooking: **"Definitely, definitely."**
- "Two eggs are about to go bad - they've been sitting there for about two weeks and I haven't touched them."
**5. What do they DO?**
- Buys groceries irregularly, roughly every week and a half depending on the point in the semester - and this semester he hasn't grocery-shopped at all.
- Lets perishables (eggs, vegetables) sit until they spoil instead of using them in time.
- When he has time: looks up a recipe and complements it with ChatGPT.
- When he doesn't: makes something very simple - a side of vegetables plus a protein, cooked in the air fryer.
- Chooses to spend extra money on convenience (eating out) instead of cooking when time-pressured, even when it isn't actually cheaper or faster.
- Eventually stops buying groceries mid-semester after recognizing the pattern isn't working for him.
**6. What do they HEAR?**
- Not directly addressed in the interview - Daniel doesn't mention advice or comments from roommates, friends, or media about food management. Worth probing in a follow-up interview.
- Lightly inferable from context: each roommate "just has their own fridge," reinforcing that food management is treated as an individual, unsupervised responsibility in his household - nobody checks in on anyone else's food.
**7. What do they THINK and FEEL?**
 
*Pains (fears, frustrations, anxieties)*
- Frustration and mild guilt about wasting more than half of what he buys.
- Feels stuck in a cycle he recognizes but hasn't managed to break.
- Time pressure feels like a hard wall: anything estimated at more than 5-10 minutes gets skipped, even when the paid alternative costs about the same in time or money.
*Gains (wants, needs, hopes)*
- Wants a fast, low-effort way to decide what to eat without having to think it through from scratch.
- Wants to stop losing money on groceries he never gets to use.
- Wants convenience without the guilt of waste - something that works *with* his real time constraints instead of assuming he'll change them.
---
 
### Empathy Map 2 - "The Campus Restaurant Decider" (based on Interview 4: Oferta GastronÃ³mica)
 
**Source:** [Link to MS2](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint1/wiki/MS2)
 
[Empathy Map 2](https://drive.google.com/file/d/15JdYA1Yj6Gkg65EBRHRDU5tOz8NlOkEI/view?usp=drive_link)
 
- *1. WHO:* A university student who usually brings food from home but occasionally buys lunch near the university. When buying food, they prioritize healthy, reasonably home-style meals and judge options mainly through price and quality. They normally reserve at least one hour for lunch, often eat alone, and may know few nearby restaurants at first, learning about them through trial and classmates.
- *2. GOAL (what do they need to DO):* Decide whether to eat the food they brought or buy a nearby meal. Find a suitable restaurant before spending time walking there, check current menus and prices, and judge healthiness, quality, portion, and value. They also need to discover new options without depending only on chance or trial-and-error and adapt when semester price increases make a familiar place poor value. Success means getting a healthy, satisfying meal at an acceptable price, with confidence before paying.
- *3. What do they SEE:* Nearby restaurant faÃ§ades, where during early semesters the first visible option may become the first restaurant they try. Menus and prices are usually available only after reaching the restaurant and asking in person. They see classmates pointing out additional places nearby and notice prices changing when a new semester begins. The real portion size, taste, and quality usually become visible only after the meal has already been purchased.
- *4. What do they SAY:* Key statements that describe their decision-making process -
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
 
### Empathy Map 3 - "The Independent Convenience Planner"
 
**Based on Juan, Interview 3: Smart Food Management**
**Source:** [Link to MS2 interview](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint1/wiki/MS2#33-interview-3---smart-food-management)
 
[Empathy Map 3](https://uniandes-my.sharepoint.com/:b:/g/personal/n_espitiam_uniandes_edu_co/IQAC7VRCFIlORr0Md_pP1TpPARIYCo-B8w1CR0rxY3wXh0w?e=y1obVm)
 
#### 1. WHO are we empathizing with?
 
Juan is a university student who lives alone near the university and manages his food decisions independently. Unlike students who regularly prepare their main meals at home, Juan usually eats his main meals outside and only occasionally orders delivery. His grocery shopping is mainly focused on smaller foods such as fruit, nuts, snacks, coffee, and similar products that help him throughout the day.
 
---
 
#### 2. What do they need to DO? (Goal)
 
* Decide efficiently where and how to obtain a meal.
* Find convenient food options near the university or his home.
* Avoid unnecessary stress when ordering food.
* Balance convenience, price, and the effort required to obtain a meal.
* Maintain control over the amount of groceries he purchases.
* Consume perishable food before it expires.
* Prioritize food according to how quickly it needs to be consumed.
* Avoid buying more food than he can realistically use.
---
 
#### 3. What do they SEE?
 
* Nearby restaurants around his home and the university.
* Delivery applications as an alternative to physically going to restaurants.
* Small quantities of groceries such as fruit, nuts, snacks, and coffee.
* Walking or transportation as realistic alternatives to ordering delivery.
* Perishable foods that need to be consumed before other products.
* His own food inventory, which is easier to manage because he lives alone.
---
 
#### 4. What do they SAY?
 
Key statements that describe Juan's experience:
 
> "Generally, I buy a lot of fruit, nuts, snacks, coffee, and things like that."
 
> "I generally order maybe two deliveries a month."
 
> "I feel that there aren't good applications, or they don't really do their job well."
 
> "I think delivery involves much more stress than it should."
 
> "In the case of Rappi, you have to pay memberships to get a decent service."
 
> "The fruits I always finish long before they start getting too ripe or bad."
 
> "I try to make a mix to use first what expires faster."
 
---
 
#### 5. What do they DO?
 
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
 
#### 6. What do they HEAR?
 
This aspect was **not directly explored during the interview**.
 
Juan did not mention recommendations from friends, classmates, family members, social media, restaurant advertisements, or online reviews as important influences on his food decisions.
 
---
 
#### 7. What do they THINK and FEEL?
 
##### Pains - fears, frustrations, anxieties
 
* Delivery applications create more stress than he believes they should.
* Paying for memberships just to obtain an acceptable level of service feels unnecessary.
* Delivery fees and additional costs can reduce the perceived value of ordering.
* Comparing delivery with physically going to a restaurant may require unnecessary effort.
* He may prefer avoiding services that add complexity instead of making the meal process easier.
##### Gains - wants, needs, hopes
 
* Wants convenient access to meals without unnecessary friction.
* Wants to maintain control over his food spending.
* Wants to continue minimizing grocery waste.
* Benefits from knowing which food should be consumed first.
* Wants realistic nearby alternatives to delivery.
* Values being able to choose between eating outside, ordering, or using what he already has.
* Wants solutions that adapt to his existing habits rather than forcing him to completely change how he eats.
---
 
### Empathy Map 4 - The Hybrid Meal Decider
 
This empathy map represents a composite prospective user derived from Interviews 3 and 4 and the food-decision Journey Map.
 
**Prepared by:** Carlos Poveda
 
**Evidence sources:**
 
- [Interview 3 - Smart Food Management](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint1/wiki/MS2#33-interview-3---smart-food-management)
- [Interview 4 - Food Options Around the University](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint1/wiki/MS2#34-interview-4---food-options-around-the-university)
- [Journey Map - From Available Food to the Final Meal Outcome](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint1/wiki/MS2#62-journey-map---from-available-food-to-the-final-meal-outcome)
#### Empathy Map Diagram
 
[View Empathy Map 4](https://github.com/user-attachments/files/31326285/EmpathyMap4.pdf)
 
#### 1. Who are we empathizing with?
 
The Hybrid Meal Decider is a university student who must regularly choose between preparing food already available at home, eating at a restaurant near the university, or ordering a meal through a delivery application.
 
The student has limited time and considers preparation effort, budget, food expiration dates, travel time, restaurant information, and expected quality before making a decision.
 
#### 2. What do they need to do?
 
- Decide how to obtain their next meal.
- Determine whether cooking is realistic within the available time.
- Identify food that should be consumed before it expires.
- Compare cooking, nearby restaurants, and delivery.
- Find current menus, prices, opening hours, and walking times.
- Avoid unnecessary spending and food waste.
- Obtain a satisfying meal without excessive time or effort.
#### 3. What do they see?
 
- Food stored at home that may remain unused.
- Perishable products approaching their expiration dates.
- Nearby restaurants with different prices and food options.
- Delivery applications with additional fees.
- Menus and prices that may only be available after visiting a restaurant.
- Recommendations from classmates.
- Uncertainty about portion size, freshness, taste, and value.
#### 4. What do they say?
 
- â€œIf something takes more than five or ten minutes to prepare, I probably will not do it.â€
- â€œSometimes paying more feels easier than cooking.â€
- â€œDelivery applications create more stress than they should.â€
- â€œPrice and quality are the two main variables I consider.â€
- â€œI usually have to visit the restaurant and ask for the menu.â€
#### 5. What do they do?
 
- Check whether food is available at home.
- Estimate how much time and effort cooking would require.
- Prepare simple meals when time is limited.
- Search for recipes when more time is available.
- Walk to nearby restaurants instead of ordering delivery.
- Ask for menus and prices in person.
- Compare restaurant prices with expected quality.
- Evaluate taste, freshness, portion size, and value after eating.
#### 6. What do they hear?
 
- Classmates recommending nearby restaurants.
- Students describing their experiences with different food options.
- Restaurant employees communicating current menus and prices.
- Informal opinions about food quality, portions, and value.
The interviews provided limited evidence about the influence of family members, advertisements, or social media.
 
#### 7. What do they think and feel?
 
##### Thinks
 
- â€œIs cooking worth the time and effort right now?â€
- â€œWhich food should I use before it expires?â€
- â€œWould walking to a restaurant be easier than ordering delivery?â€
- â€œDoes this restaurant offer enough quality for its price?â€
- â€œWhich alternative is best for my current time and budget?â€
##### Feels
 
- Uncertain when evaluating an unfamiliar restaurant.
- Frustrated when food expires before being used.
- Stressed by delivery fees and unreliable service.
- Resistant to cooking when preparation appears time-consuming.
- Disappointed when a meal has poor quality or a small portion.
- Satisfied after finding a convenient and affordable option.
##### Pains
 
- Food may be forgotten until it expires.
- Cooking may require too much time or effort.
- Restaurant menus and prices may be unavailable before arriving.
- Food quality and portion size are difficult to evaluate before purchasing.
- Delivery applications may introduce fees and unnecessary stress.
- Comparing alternatives requires information from different sources.
##### Gains
 
- Make faster and more confident meal decisions.
- Identify food that should be consumed soon.
- Receive quick recipe suggestions.
- Compare cooking, restaurants, and delivery in one place.
- Access updated menus, prices, and opening hours.
- Reduce food waste and unnecessary spending.
---
 
## 6. Business Questions
 
The final version must contain 14 business questions: at least two Type 1, four Type 2, four Type 3, two Type 4, and two Type 5 questions.
 
> **FALTA COMPLETAR - VER ISSUE [#20](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint1/issues/20)**
 
The business questions were classified according to the framework presented in the course. Type 1 focuses on application telemetry; Type 2 provides information directly to users; Type 3 supports decisions about application features; Type 4 obtains business value from aggregated data; and Type * combines objectives from multiple types.
 
| ID | Type | Business Question | Decision Supported | Required Data | Data Source | Answer Presentation |
|---|---|---|---|---|---|---|
| BQ1 | Type 1 | Which device model, operating-system version, and application version combinations have a crash rate above 1% or a 95th-percentile loading time above two seconds on the meal-comparison screen? | Prioritize performance and stability improvements for problematic device and software combinations. | Crashes, screen-loading times, device model, OS version, application version, and screen identifier. | Internal CampusMeal telemetry and crash logs. | Internal development dashboard with tables and performance charts. |
| BQ2 | Type 2 | Which items in the current user's inventory will expire within the next three days, and in what order should they be consumed? | Help the user prioritize food before it spoils. | User inventory, expiration dates, quantities, and consumption status. | CampusMeal food inventory. | Expiration-warning list and push notification on the user's device. |
| BQ3 | Type 2 | Given the current user's available ingredients, dietary preferences, and maximum preparation time, which recipes satisfy all three conditions? | Help the user select a realistic meal that can be prepared with available food. | Available ingredients, dietary preferences, preparation-time limit, and recipe requirements. | CampusMeal inventory and profile, combined with a recipe catalog. | Ranked recipe cards displayed in the application. |
| BQ4 | Type 2 | Which currently open restaurants are reachable within the user's available lunch time and offer at least one meal within the user's budget and dietary preferences? | Help the user choose an appropriate nearby restaurant before walking there. | Current location, available time, restaurant location, opening status, menus, prices, and dietary categories. | CampusMeal profile and restaurant catalog, combined with a public map service. | Ranked restaurant list and map displayed to the user. |
| BQ5 | Type 2 | Among cooking, walking to a restaurant, and ordering delivery, which available alternative has the lowest combined estimated time and cost while prioritizing food that expires within three days? | Help the user choose between realistic meal alternatives. | Preparation time, travel time, delivery time, cost, inventory, and expiration dates. | CampusMeal inventory and interaction data, restaurant information, and public map data. | Three-option comparison screen with a recommended alternative. |
| BQ6 | Type 3 | Which core CampusMeal features are used fewer than two times per month by at least 80% of monthly active users? | Identify features that should be redesigned, simplified, repositioned, or removed. | Feature events, user identifiers, monthly active users, and usage frequency. | CampusMeal interaction logs. | Internal feature-adoption dashboard. |
| BQ7 | Type 3 | Which food-registration method-manual entry, barcode scanning, receipt scanning, or photograph recognition-has the highest completion rate and the lowest abandonment rate? | Decide which registration methods should be prioritized or redesigned. | Registration method, start events, completion events, abandonment events, and processing errors. | CampusMeal food-registration logs. | Funnel chart comparing completion and abandonment by method. |
| BQ8 | Type 3 | Which recommendation explanation-lower cost, shorter time, reduced food waste, or better preference match-produces the highest selection rate? | Decide which explanations should be emphasized in the recommendation interface. | Recommendation displayed, explanation type, selection event, and user context. | CampusMeal recommendation and interaction logs. | Internal comparison chart showing selection rate by explanation. |
| BQ9 | Type 4 | Which anonymized meal categories, price ranges, and hours show the highest demand in each campus zone, and how could these aggregated trends support restaurant partners' menu and promotion decisions? | Determine whether anonymized demand reports can provide value to restaurant partners. | Anonymized searches, selections, meal categories, price ranges, timestamps, and approximate campus zones. | Aggregated CampusMeal interaction data. | Partner report containing demand charts and zone-level heat maps. |
| BQ10 | Type * | Which restaurant categories have high anonymized demand but low current availability in each campus zone, so CampusMeal can recommend suitable alternatives to users while providing aggregated opportunity reports to restaurant partners? | Improve user recommendations while also creating potential value for restaurant partners. | User preferences, anonymized demand, restaurant supply, categories, zones, menus, and selections. | CampusMeal interaction data and restaurant catalog. | Personalized alternatives for users and an aggregated opportunity dashboard for authorized partners. |
 
---
 
## 7. VD Map
 
The final VD Map must contain all 14 business questions. Every data source must be obtainable through CampusMeal or be publicly available.
 
> **FALTA COMPLETAR - VER ISSUE [#21](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint1/issues/21)**
 
The CampusMeal VD Map follows the course structure:
 
**Raw Data â†’ Aggregation or Processing â†’ Visualization â†’ Business Question**
 
| BQ | Raw Data | Processing | Visualization |
|---|---|---|---|
| BQ1 | Crash logs, loading times, device model, OS version, app version | Group by device and version; calculate crash rate and 95th-percentile loading time; filter values above the thresholds | Internal performance table and trend chart |
| BQ2 | Inventory, expiration dates, quantities, consumption status | Calculate remaining days; filter items expiring within three days; sort by expiration | User expiration-warning list and push notification |
| BQ3 | Inventory, preferences, time limit, recipe requirements | Filter recipes by ingredients, dietary compatibility, and preparation time; rank matches | Ranked recipe cards |
| BQ4 | User location, available time, budget, dietary preferences, restaurant menus and hours | Filter open restaurants; estimate walking time; filter by budget and diet; rank results | Restaurant map and ranked list |
| BQ5 | Preparation time, travel time, delivery time, cost, inventory, expiration risk | Calculate estimated time and cost for each alternative; prioritize expiring food; rank alternatives | Cook/walk/order comparison screen |
| BQ6 | Feature events, user IDs, monthly-active-user records | Count monthly use per feature and user; calculate percentage below the usage threshold | Feature-adoption dashboard |
| BQ7 | Registration starts, completions, abandonment events, errors, registration method | Calculate completion, abandonment, and error rates by method | Registration funnel chart |
| BQ8 | Recommendation impressions, explanation type, selections, user context | Calculate selection rate for each explanation and compare by context | Explanation-effectiveness bar chart |
| BQ9 | Anonymized searches and selections, categories, prices, times, campus zones | Remove identifiers; aggregate demand by category, price range, time, and coarse zone | Partner demand report and heat map |
| BQ10 | Anonymized demand, restaurant supply, categories, zones, preferences | Aggregate demand and supply; calculate demand-supply gaps; rank alternatives | User recommendations and authorized partner opportunity dashboard |
 
### VD Map Data Availability
 
All raw-data sources are either generated through CampusMeal interactions or obtained through public or authorized restaurant and map services.
 
Continuous arrows in the VD Map represent data sources already available through the proposed solution. Dotted arrows represent external or partner sources whose availability must still be validated.
 
[View the VD Map](https://drive.google.com/file/d/16vooP_BktTMNPTiaUY13ODa-KzgCb9um/view?usp=sharing)
 
<a href="https://github.com/user-attachments/assets/13482a1e-b77f-43fe-b6ef-efb6807cefc3" target="_blank">
  <img src="https://github.com/user-attachments/assets/13482a1e-b77f-43fe-b6ef-efb6807cefc3" alt="VD map" width="100%" />
</a>
[VD map.drawio.pdf](https://github.com/user-attachments/files/31557448/VD.map.drawio.pdf)
 
---
 
## 8. Functional Scenarios
 
For a group of four, this section must contain at least eight functional scenarios. Each scenario must specify the user action, system response, and execution context.
 
> **FALTA COMPLETAR - VER ISSUE [#22](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint1/issues/22)**
 
---
 
## 9. Quality Scenarios
 
For a group of four, this section must contain at least eight quality scenarios. Each scenario must specify its name, quality attribute, application status and context, change in context, and system reaction.
 
> **FALTA COMPLETAR - VER ISSUE [#23](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint1/issues/23)**