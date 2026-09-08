# Sprint 2

# 1. Implemented Business Questions

The selected questions prioritize the core CampusMeal experience: reducing food waste, finding contextually suitable restaurants, comparing meal alternatives, and evaluating the effectiveness of recommendation explanations. This scope also connects the user-facing Type 2 questions with the analytics pipeline used to support product decisions.

| ID | Business Question | Type | Responsible Member | Brief Rationale |
|---|---|---|---|---|
| BQ2 | Which items in the current user's inventory will expire within the next three days, and in what order should they be consumed? | Type 2 | **[MEMBER 1 FULL NAME]** | This question directly supports the student by identifying food that should be consumed soon. It was selected because expiration tracking is one of the main CampusMeal functionalities and responds to the food-waste problem identified during Sprint 1. The backend filters active inventory items, calculates their remaining days, and returns them ordered by urgency for presentation in the mobile application. |
| BQ4 | Which currently open restaurants are reachable within the user's available lunch time and offer at least one meal within the user's budget and dietary preferences? | Type 2 | **Juan Pablo Bedoya Cruz** | This question implements the context-aware functionality selected for Sprint 2. It combines the user's approximate location, current time, available lunch time, budget, dietary preferences, restaurant opening hours, menus, prices, and estimated walking time. The result is presented as a ranked restaurant list in both mobile applications. |
| BQ5 | Among cooking, walking to a restaurant, and ordering delivery, which available alternative has the lowest combined estimated time and cost while prioritizing food that expires within three days? | Type 2 | **[MEMBER 3 FULL NAME]** | This question represents the main smart feature of CampusMeal. It integrates inventory, expiration risk, preparation time, restaurant information, travel time, delivery estimates, and cost. The backend evaluates and ranks the three alternatives and returns the recommended option together with an explanation of the factors that influenced the result. |
| BQ8 | Which recommendation explanation—lower cost, shorter time, reduced food waste, or better preference match—produces the highest selection rate? | Type 3 | **[MEMBER 4 FULL NAME]** | This question provides evidence that the analytics pipeline supports product decisions. The system records recommendation impressions, the explanation associated with each recommendation, and the option selected by the user. These events are aggregated to determine which explanation produces the highest selection rate and should receive greater emphasis in the interface. |

## 1.1 Business Question Traceability

| Business Question | Main Data Sources | Processing | Result |
|---|---|---|---|
| BQ2 | User inventory, expiration dates, quantities, and consumption status | Calculate remaining days, filter items expiring within three days, and sort by urgency | Prioritized expiration list in the mobile application |
| BQ4 | User context, restaurant catalog, menus, prices, opening hours, dietary categories, and routing information | Filter open restaurants, calculate estimated walking time, apply budget and dietary restrictions, and rank valid alternatives | Context-aware restaurant list |
| BQ5 | Inventory, recipes, preparation time, restaurant options, delivery estimates, costs, and expiration risk | Calculate normalized scores for cooking, walking, and ordering; rank the alternatives and generate explanations | Cook / Walk / Order comparison screen |
| BQ8 | Recommendation impressions, explanation types, selections, timestamps, and user context | Calculate the selection rate for each explanation type and compare the results | Recommendation-effectiveness chart |

## 1.2 Relationship With the Analytics Pipeline

The mobile applications and backend generate the data required to answer these Business Questions:

1. Inventory changes are recorded when users add, update, consume, or remove food items.
2. Contextual restaurant searches record the filters and context used in each request.
3. Meal comparisons record the alternatives generated, their scores, and their explanations.
4. User selections are recorded as analytics events.
5. The analytics processor aggregates the collected events and produces the results required by each question.

The Type 2 questions provide immediate personalized answers to the user, while BQ8 analyzes accumulated interaction events to support improvements to the recommendation experience.

## 1.3 Individual Responsibilities

Each responsible member must contribute to all the elements required to implement their assigned Business Question:

- Definition of the required data.
- Backend processing or aggregation logic.
- API endpoint or analytics query.
- Connection with the corresponding mobile view or dashboard.
- Automated tests.
- Documentation of the implemented solution.
- Repository evidence through issues, commits, pull requests, and code reviews.