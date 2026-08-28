# MS4 - Integrating Analytics

## Selected Problem

University students often struggle to decide what and where to eat during the day because they have limited time and incomplete information about nearby food options. Restaurant menus, prices, portion sizes, and food quality are hard to compare in advance, while food at home may expire and become waste. This uncertainty can increase decision time, unnecessary spending, and food waste.

## Proposed Solution

**CampusMeal** is a mobile application that helps students make faster and better-informed food decisions by centralizing updated restaurant menus, prices, reviews, and relevant meal information. It can also include smart features such as tracking food expiration dates, suggesting meals based on available ingredients, comparing the cost and time of preparing food versus buying it, and providing personalized recommendations according to the user's preferences and context.

## Extra Analytics Persona

[Persona file](https://drive.google.com/file/d/1dztIs_cBzDOU_HetdIb__foipK0UqZC9/view?usp=sharing)
<img width="1224" height="1882" alt="Analytical_Persona" src="https://github.com/user-attachments/assets/8613bb03-2dd0-40b2-8e09-0dd5218612d8" />

## Problems-Alternatives-Solutions (PAS) Hypotheses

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

## Context Canvas

[Canvas file](https://drive.google.com/file/d/1lYZ0Yo0SPaxOVtlNF-7wFc0E_xXrMFoN/view?usp=sharing)

<img width="1600" height="884" alt="WhatsApp Image 2026-08-26 at 9 16 04 AM" src="https://github.com/user-attachments/assets/1d738416-bfda-4a54-a4c8-aff3910afbb7" />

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
 
## Business Questions

The business questions were classified according to the framework presented in the course. Type 1 focuses on application telemetry; Type 2 provides information directly to users; Type 3 supports decisions about application features; Type 4 obtains business value from aggregated data; and Type * combines objectives from multiple types.

| ID | Type | Business Question | Decision Supported | Required Data | Data Source | Answer Presentation |
|---|---|---|---|---|---|---|
| BQ1 | Type 1 | Which device model, operating-system version, and application version combinations have a crash rate above 1% or a 95th-percentile loading time above two seconds on the meal-comparison screen? | Prioritize performance and stability improvements for problematic device and software combinations. | Crashes, screen-loading times, device model, OS version, application version, and screen identifier. | Internal CampusMeal telemetry and crash logs. | Internal development dashboard with tables and performance charts. |
| BQ2 | Type 2 | Which items in the current user's inventory will expire within the next three days, and in what order should they be consumed? | Help the user prioritize food before it spoils. | User inventory, expiration dates, quantities, and consumption status. | CampusMeal food inventory. | Expiration-warning list and push notification on the user's device. |
| BQ3 | Type 2 | Given the current user's available ingredients, dietary preferences, and maximum preparation time, which recipes satisfy all three conditions? | Help the user select a realistic meal that can be prepared with available food. | Available ingredients, dietary preferences, preparation-time limit, and recipe requirements. | CampusMeal inventory and profile, combined with a recipe catalog. | Ranked recipe cards displayed in the application. |
| BQ4 | Type 2 | Which currently open restaurants are reachable within the user's available lunch time and offer at least one meal within the user's budget and dietary preferences? | Help the user choose an appropriate nearby restaurant before walking there. | Current location, available time, restaurant location, opening status, menus, prices, and dietary categories. | CampusMeal profile and restaurant catalog, combined with a public map service. | Ranked restaurant list and map displayed to the user. |
| BQ5 | Type 2 | Among cooking, walking to a restaurant, and ordering delivery, which available alternative has the lowest combined estimated time and cost while prioritizing food that expires within three days? | Help the user choose between realistic meal alternatives. | Preparation time, travel time, delivery time, cost, inventory, and expiration dates. | CampusMeal inventory and interaction data, restaurant information, and public map data. | Three-option comparison screen with a recommended alternative. |
| BQ6 | Type 3 | Which core CampusMeal features are used fewer than two times per month by at least 80% of monthly active users? | Identify features that should be redesigned, simplified, repositioned, or removed. | Feature events, user identifiers, monthly active users, and usage frequency. | CampusMeal interaction logs. | Internal feature-adoption dashboard. |
| BQ7 | Type 3 | Which food-registration method—manual entry, barcode scanning, receipt scanning, or photograph recognition—has the highest completion rate and the lowest abandonment rate? | Decide which registration methods should be prioritized or redesigned. | Registration method, start events, completion events, abandonment events, and processing errors. | CampusMeal food-registration logs. | Funnel chart comparing completion and abandonment by method. |
| BQ8 | Type 3 | Which recommendation explanation—lower cost, shorter time, reduced food waste, or better preference match—produces the highest selection rate? | Decide which explanations should be emphasized in the recommendation interface. | Recommendation displayed, explanation type, selection event, and user context. | CampusMeal recommendation and interaction logs. | Internal comparison chart showing selection rate by explanation. |
| BQ9 | Type 4 | Which anonymized meal categories, price ranges, and hours show the highest demand in each campus zone, and how could these aggregated trends support restaurant partners' menu and promotion decisions? | Determine whether anonymized demand reports can provide value to restaurant partners. | Anonymized searches, selections, meal categories, price ranges, timestamps, and approximate campus zones. | Aggregated CampusMeal interaction data. | Partner report containing demand charts and zone-level heat maps. |
| BQ10 | Type * | Which restaurant categories have high anonymized demand but low current availability in each campus zone, so CampusMeal can recommend suitable alternatives to users while providing aggregated opportunity reports to restaurant partners? | Improve user recommendations while also creating potential value for restaurant partners. | User preferences, anonymized demand, restaurant supply, categories, zones, menus, and selections. | CampusMeal interaction data and restaurant catalog. | Personalized alternatives for users and an aggregated opportunity dashboard for authorized partners. |

## VD Map
 
The CampusMeal VD Map follows the course structure:

**Raw Data → Aggregation or Processing → Visualization → Business Question**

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

<img width="2552" height="1313" alt="VD map drawio" src="https://github.com/user-attachments/assets/6881c8d4-ecf6-406b-b5a4-238eb926d106" />

[VD map.drawio.pdf](https://github.com/user-attachments/files/31557448/VD.map.drawio.pdf)

