# Sprint 2

# Important Links
* [CampusMeal Back](https://github.com/ConstruccionAplicacionesMovilesGrupo24/CampusMealBack)
* [CampusMeal Front Kotlin](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin)
* [CampusMeal Front Swift](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift)
* [Ethics video](https://youtu.be/Z_QJbMe9Occ)

## 1. Implemented Business Questions

The team prioritized BQ2, BQ4 and BQ5 because they connect food-waste prevention with a practical meal decision: identify food nearing expiration, find restaurants that fit the current context, and compare cooking, walking and ordering. BQ8 then evaluates which explanation is associated with users choosing an alternative, using historical impression and selection events to inform later product decisions.

| ID | Business Question | Type | Responsible Member | Brief Rationale |
|---|---|---|---|---|
| BQ2 | Which items in the current user's inventory will expire within the next three days, and in what order should they be consumed? | Type 2 | **Juan Pablo Bedoya Cruz** | Food nearing expiration is easy to overlook when deciding what to eat; showing it in urgency order makes it usable at decision time. The backend scopes active items to the signed-in user, computes `remainingDays` on the Bogotá calendar, and sorts those due within three days; Android displays the backend order, and Swift Home consumes the same endpoint through `InventoryRepository`, integrated by Carlos in [Swift PR #28](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/28). |
| BQ4 | Which currently open restaurants are reachable within the user's available lunch time and offer at least one meal within the user's budget and dietary preferences? | Type 2 | **Natalia Espitia** | The answer changes with the user’s location or chosen campus, request time, available minutes, budget and dietary preferences. The backend combines those inputs with restaurant hours, available meals and walking estimates; Android provides the context form and displays the resulting list. The Swift search and detail integration is implemented in `RestaurantsRepository` and its views, integrated by Carlos in [Swift PR #29](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/29); shared context and device location were added in [Swift PR #34](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/34). |
| BQ5 | Among cooking, walking to a restaurant, and ordering delivery, which available alternative has the lowest combined estimated time and cost while prioritizing food that expires within three days? | Type 2 | **Daniel Vargas** | This is CampusMeal's main smart feature. It integrates the user's inventory (soon-to-expire ingredients), the restaurant catalog, walking-time estimates from the route provider, and the cost of each alternative. The backend evaluates Cook/Walk/Order with four independent strategies (time, budget, expiration priority, context compatibility — Strategy pattern), averages the four scores, and returns the recommended alternative together with an explanation generated from the dominant strategy. Implemented in `src/recommendations/` (backend, NestJS) and consumed from `iOS/Feature/Decision/DecisionRepository.swift` + `ComparisonView.swift` (Swift). Verified end to end against real seeded data in PostgreSQL. |
| BQ8 | Which recommendation explanation—lower cost, shorter time, reduced food waste, or better preference match—produces the highest selection rate? | Type 3 | **Carlos Poveda** | An impression and a later choice can be connected to the same persisted recommendation, whose explanation type is stored by the backend. The BQ8 query groups distinct displayed and selected recommendations by that explanation type and returns a selection rate, giving the team evidence about which explanations are associated with choices. Carlos implemented the iOS `AnalyticsTracker` and connected impression/selection calls in `ComparisonView` ([Swift PR #31](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/31)), alongside the [backend BQ8 implementation](https://github.com/ConstruccionAplicacionesMovilesGrupo24/CampusMealBack/pull/14). |

### 1.1 Business Question Traceability

| Business Question | Main Data Sources | Processing | Result |
|---|---|---|---|
| BQ2 | User inventory, expiration dates, quantities, and consumption status | Calculate remaining days, filter items expiring within three days, and sort by urgency | Prioritized expiration list in the mobile application |
| BQ4 | User context, restaurant catalog, menus, prices, opening hours, dietary categories, and routing information | Filter open restaurants, calculate estimated walking time, apply budget and dietary restrictions, and rank valid alternatives | Context-aware restaurant list |
| BQ5 | Inventory, preparation time, restaurant options, delivery estimates, costs, and expiration risk | Calculate normalized scores for cooking, walking, and ordering via four independent strategies (time, budget, expiration priority, context compatibility); rank the alternatives and generate explanations | Cook / Walk / Order comparison screen |
| BQ8 | Recommendation impressions, explanation types, selections, timestamps | Calculate the selection rate for each explanation type and compare the results | JSON metrics by explanation type (`impressions`, `selections`, `selectionRate`), available through the analyst API |

### 1.2 Relationship With the Analytics Pipeline

The mobile applications and backend generate the data required to answer these Business Questions:

- Inventory changes are recorded when users add, update, consume, or remove food items.
- Contextual restaurant searches record the filters and context used in each request.
- Meal comparisons record the alternatives generated, their scores, and their explanations.
- User selections are recorded as analytics events (idempotent via `clientEventId`, so retries never double-count).
- The analytics processor aggregates the collected events and produces the results required by each question.

The Type 2 questions provide immediate personalized answers to the user, while BQ8 analyzes accumulated interaction events to support improvements to the recommendation experience.

**Implementation clarification:** BQ2, BQ4 and BQ5 are computed when their endpoints are called. BQ5 persists recommendation runs and alternatives; BQ8 stores impression and selection events and aggregates them in PostgreSQL. The reviewed backend does not persist every contextual restaurant search as an analytics event, and the BQ8 endpoint returns JSON metrics rather than a chart.

### 1.3 Individual Responsibilities

Each responsible member must contribute to all the elements required to implement their assigned Business Question:

- Definition of the required data.
- Backend processing or aggregation logic.
- API endpoint or analytics query.
- Connection with the corresponding mobile view or dashboard.
- Automated tests.
- Documentation of the implemented solution.
- Repository evidence through issues, commits, pull requests, and code reviews.


### 1.4 Carlos Poveda — implementation evidence

The following changes are recorded under Carlos Poveda in the Swift commit history and/or submitted through `CarlosPovedar1`. Business-question ownership and implementation on each platform are listed separately: implementing the Swift consumer does not transfer ownership of another member's backend work.

| Contribution | Concrete implementation | Repository evidence |
|---|---|---|
| Home screen foundation | Context summary and expiring-inventory presentation | [Commit `f5689dd`](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/commit/f5689dd), [Issue #8](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/issues/8) |
| Comparison screen foundation | Cook / Walk / Order comparison UI | [Commit `486cf44`](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/commit/486cf44), [Issue #9](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/issues/9) |
| BQ2 integration on iOS | Inventory DTOs/repository; Home consumes live expiring-item results with loading, empty and error states. The separate Inventory tab remains a placeholder in published `main` | [Swift PR #28](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/28), [commit `6c2972c`](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/commit/6c2972c) |
| BQ4 integration on iOS | Restaurant search, detail and backend route-status presentation | [Swift PR #29](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/29), [commit `8911169`](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/commit/8911169) |
| BQ5 integration on iOS | Replaces the local recommender with `DecisionRepository`; renders the server's ranking, scores and explanations | [Swift PR #30](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/30), [commit `dc56d1b`](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/commit/dc56d1b) |
| BQ8 event generation on iOS | `AnalyticsTracker`, impression/selection calls and retry-stable event identifiers | [Swift PR #31](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/31), [commit `1d97b10`](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/commit/1d97b10) |
| BQ8 backend | Analytics-event ingestion and explanation-selection aggregation | [Backend PR #14](https://github.com/ConstruccionAplicacionesMovilesGrupo24/CampusMealBack/pull/14) |

Swift PRs #28–#31 are merged. Their integrated changes reached `main` through [Swift PR #35](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/35), merged on September 25, 2026 (Bogotá time). [Backend PR #14](https://github.com/ConstruccionAplicacionesMovilesGrupo24/CampusMealBack/pull/14) is also merged. These links establish implementation and integration; peer review and runtime verification require their own evidence.


### 1.5 Carlos Poveda — BQ8 implementation and verification

**What BQ8 delivers.** Swift sends an impression when a comparison with alternatives is displayed and a selection when an option is chosen. Both events refer to the backend's `recommendationId`. Each event keeps the same `clientEventId` across retries, allowing the backend to ignore duplicate deliveries. The backend checks recommendation ownership and derives the explanation type from the stored recommendation; the client does not supply that category.

An analyst calls `GET /api/v1/analytics/explanation-selection?from=YYYY-MM-DD&to=YYYY-MM-DD` to obtain JSON metrics. For each explanation type, `selectionRate` is the number of distinct selected recommendations divided by the number of distinct displayed recommendations. A selection also counts as evidence of display if its impression was lost. Dates use the Bogotá calendar. These rates describe observed choices; they do not establish that an explanation caused a choice. No BQ8 chart or dashboard is included in Carlos's delivered scope.

**Existing evidence.** The [backend BQ8 verification record](https://github.com/ConstruccionAplicacionesMovilesGrupo24/CampusMealBack/blob/main/docs/ISSUE_07_ANALYTICS_BQ8.md#verification-2026-09-24-local-postgresql) records a September 24 local PostgreSQL run covering accepted events, duplicate delivery, invalid payloads, ownership, analyst access, date ranges and aggregation. This is historical backend evidence, not a new iOS end-to-end run on October 2. The [verification script](https://github.com/ConstruccionAplicacionesMovilesGrupo24/CampusMealBack/blob/main/scripts/verify-issue-07.sh) contains the reproducible requests. It uses fixed September/October 2026 dates and prints responses for inspection; it is not an assertion-based test suite and does not operate the Swift UI.

**Delivery verification checklist.** Use the published Swift `main`, a running test backend with migrations and demo data, and a signed-in test user. The iOS base URL currently targets `http://localhost:3000/api/v1/`; an iPhone requires a backend address reachable from that device. Record the tested commit, date, simulator/device, expected result, actual result and an evidence link. Do not include passwords or access tokens in evidence.

**Runtime verification — October 2, 2026.** Swift `main` at `07a9247`, physical iPhone, local backend (NestJS + PostgreSQL in Docker) with seeded demo data, signed in as the demo user.

| Carlos's flow | Check | Expected result | Result (Oct 2) |
|---|---|---|---|
| Home / BQ2 | Open Home with seeded expiring items | Backend-prioritized items | ✅ Yogurt (today), Whole milk (1 day), Spinach (3 days), in backend order |
| Restaurants / BQ4 | Search with shared context and open a result | Backend list and detail | ✅ Before seeding restaurants: empty state shown correctly. After seeding: Green Bowl and Sushi Rápido listed; Sushi Rápido detail shows address, price and meals |
| Comparison / BQ5 client | Open comparison and choose an option | Backend ranking, costs and explanations | ✅ Cook at home (83, #1) and Walk to Green Bowl (40); choosing Walk shows "Chosen" |
| BQ8 iOS events | Choose an option while watching backend logs | HTTP 202 | ✅ `POST /api/v1/analytics/events 202` logged on selection |
| BQ8 report | Query today's range as analyst | HTTP 200 with JSON counts | ✅ `BUDGET_PRIORITY`: 17 impressions, 6 selections, rate 0.3529 |
| BQ8 access control | Query the report as a regular user | HTTP 403 | ✅ Regular user receives `403 FORBIDDEN`; analyst receives HTTP 200 |
| BQ8 duplicate delivery | Resend same `clientEventId` | No extra stored event | Historical backend check (Sep 24); not rerun at row level today |
| Error handling | Stop the API, open Restaurants, restart the API and tap "Try again" | Clear error and working retry | ✅ "Couldn't load restaurants. Check your connection and try again." with a Try again button; after restarting the API, Try again loaded the list |

#### Evidence

**Home / BQ2 — expiring items from the backend**

<img src="https://raw.githubusercontent.com/wiki/ConstruccionAplicacionesMovilesGrupo24/Sprint1/images/carlos-sprint2-oct2/01-home-bq2.png" width="220" alt="01-home-bq2" />

**Restaurants / BQ4 — empty state, list and detail**

<img src="https://raw.githubusercontent.com/wiki/ConstruccionAplicacionesMovilesGrupo24/Sprint1/images/carlos-sprint2-oct2/02-restaurants-vacio.png" width="220" alt="02-restaurants-vacio" /> <img src="https://raw.githubusercontent.com/wiki/ConstruccionAplicacionesMovilesGrupo24/Sprint1/images/carlos-sprint2-oct2/03-restaurants-lista.png" width="220" alt="03-restaurants-lista" /> <img src="https://raw.githubusercontent.com/wiki/ConstruccionAplicacionesMovilesGrupo24/Sprint1/images/carlos-sprint2-oct2/04-restaurant-detalle.png" width="220" alt="04-restaurant-detalle" />

**Comparison / BQ5 — backend ranking and selection**

<img src="https://raw.githubusercontent.com/wiki/ConstruccionAplicacionesMovilesGrupo24/Sprint1/images/carlos-sprint2-oct2/05-comparison.png" width="220" alt="05-comparison" /> <img src="https://raw.githubusercontent.com/wiki/ConstruccionAplicacionesMovilesGrupo24/Sprint1/images/carlos-sprint2-oct2/06-comparison-chosen.png" width="220" alt="06-comparison-chosen" />

**Error handling — API stopped, then recovered with "Try again"**

<img src="https://raw.githubusercontent.com/wiki/ConstruccionAplicacionesMovilesGrupo24/Sprint1/images/carlos-sprint2-oct2/07-error.png" width="220" alt="07-error" /> <img src="https://raw.githubusercontent.com/wiki/ConstruccionAplicacionesMovilesGrupo24/Sprint1/images/carlos-sprint2-oct2/08-error-recuperado.png" width="220" alt="08-error-recuperado" />

**Inventory tab — placeholder in published `main`**

<img src="https://raw.githubusercontent.com/wiki/ConstruccionAplicacionesMovilesGrupo24/Sprint1/images/carlos-sprint2-oct2/09-inventory-placeholder.png" width="220" alt="09-inventory-placeholder" />

**BQ8 selection event (backend log)**

```text
POST /api/v1/analytics/events 202
```

**BQ8 report — analyst (HTTP 200)**

```json
{
  "from": "2026-10-02",
  "to": "2026-10-02",
  "results": [
    {
      "explanationType": "BUDGET_PRIORITY",
      "impressions": 17,
      "selections": 6,
      "selectionRate": 0.3529
    }
  ]
}
```

**BQ8 report — regular user (HTTP 403)**

```json
{
  "statusCode": 403,
  "code": "FORBIDDEN",
  "message": "You do not have permission to access this resource"
}
```

**Observations from this run:** no Order alternative appeared with the seeded data; only `BUDGET_PRIORITY` was exercised; the "Chosen" indicator resets when leaving the screen (each visit creates a new recommendation, and the selection is stored in the backend); the Home greeting name is fixed; the Comparison title overlaps the status bar when scrolling (visible in 06-comparison-chosen.png).

For the BQ8 demonstration, keep one comparison screenshot, the corresponding impression/selection records, and the analyst response for that date range. Use the shared recommendation identifier to connect them. To verify duplicate handling, compare stored rows as well as metrics: an unchanged rate alone does not prove that no duplicate row was inserted. Screenshots of a successful comparison alone do not establish that analytics reached the backend.

**Remaining scope limits.** The separate Inventory tab and Profile remain placeholders in published Swift `main`. Carlos's BQ2 integration is displayed in Home. Analytics has bounded retries and in-memory deduplication, with no persistent offline queue. These limits and the pending runtime checks are not marked as completed by this documentation update.

---

## CampusMeal Analytics Pipeline

### Pipeline description

The Android and iOS applications collect user preferences, inventory information, context data, and recommendation interactions.

The NestJS REST API receives and validates the data. It also obtains restaurant and route information from an external walking-route provider through a dedicated adapter.

PostgreSQL stores operational records and analytics events in a centralized database.

The operational analytics process uses the stored data to answer:

- BQ2: Which inventory products are close to expiration?
- BQ4: Which restaurants are appropriate for the user's current context?
- BQ5: Which option is more convenient among cooking, walking to a restaurant, or ordering food?

The historical analytics process uses recommendation interaction events to answer:

- BQ8: Which recommendation explanations achieve the highest user selection rate?

The backend returns the calculated results through the REST API so that both mobile applications can display the same recommendations.

When users view or select a recommendation, the application sends a new analytics event to the backend (`POST /api/v1/analytics/events`, idempotent via `clientEventId`). This interaction completes the feedback loop used by BQ8.

## CampusMeal Analytics Pipeline

<img width="543" height="724" alt="Imagen de Analytics pipeline" src="https://github.com/user-attachments/assets/51768956-7251-4c77-8642-08defc3ea70b" />

---

## Complete Application Architecture Design

### 1. Architectural Overview

CampusMeal follows a client-server architecture supported by a single NestJS backend. The Android application developed in Kotlin and the iOS application developed in Swift consume the same versioned REST API (`/api/v1`).

The backend centralizes authentication, inventory management, contextual recommendations, smart decision logic, external-service integration, and analytics processing. PostgreSQL stores the operational and analytical data.

**Diagram 1 — System Architecture**

<img width="1200" height="720" alt="CampusMeal_system_architecture drawio" src="https://github.com/user-attachments/assets/0a12df14-ce9d-485f-96e7-026acd7ab203" />

[Diagram 1 draw.io viewer](https://drive.google.com/file/d/1511Oc2QCfO5j37lTl1YTknNLrCPl18ek/view?usp=sharing)


**Diagram 1 justification**

A single modular NestJS API keeps authentication, validation, inventory priorities, restaurant filtering, comparison scores and BQ8 aggregation consistent across Android and iOS. PostgreSQL stores the related users, inventory, restaurants, recommendation runs and events; clients collect context and render the API results while keeping their own navigation and local state.

#### Main component responsibilities

| Component | Main responsibilities |
|---|---|
| Android application | Kotlin user interface, context collection, authentication screens, recommendation presentation, local state and analytics-event generation |
| iOS application | Swift implementation of the same user journeys using the shared API contract: `Core/Network` (APIClient), `Core/Session` (Keychain-backed SessionManager with automatic 401 refresh/retry), `Core/Location` (CLLocationManager wrapper), and one `Feature/<X>/` module per screen (models + repository + SwiftUI view) |
| REST API | Common communication interface, request validation, API versioning and standardized responses |
| Authentication module | Registration, login, password protection, JWT generation and authorization |
| Users and inventory module | User profile, dietary preferences, budget, ingredients and expiration dates |
| Context and recommendation module | Context processing, restaurant discovery, route estimation and smart comparison |
| Analytics module | Interaction-event ingestion, BQ calculations and aggregated results |
| PostgreSQL | Centralized operational and analytical data storage |
| External services | Walking-route/time estimation via a Route Provider Port, isolating provider credentials and response shapes from business logic |

### 2. Architectural Design and Component Communication

The mobile clients communicate with the backend using HTTPS requests and JSON responses. Every protected operation includes a JWT access token.

For contextual recommendations, the mobile application sends the available context, such as location, available time, budget and current date. The backend combines this information with the user's preferences, inventory and external restaurant or route data.

**Diagram 2 — Contextual Recommendation Flow**

<img width="659" height="470" alt="Contextual Recommendation Flow drawio" src="https://github.com/user-attachments/assets/3f5fa37d-d30d-41f4-9f41-53d648132cd5" />

[Diagram 2 viewer draw.io](https://drive.google.com/file/d/1Jpp-z1nixkyufj351mgEjY9V4sdamxFD/view?usp=sharing)

**Diagram 2 justification**

The backend owns the entire Cook/Walk/Order comparison so both platforms always render the same ranking. The recommendation service combines three inputs: the context supplied by the mobile client (location, available time, budget, dietary preferences), the user's stored inventory (for the Cook candidate's expiring ingredients), and restaurant/route data obtained through the Route Provider adapter (for the Walk and Order candidates). Doing this calculation once, server-side, avoids Android and iOS ever computing different scores from the same inputs, and the `recommendationId` returned to the client is the same identifier later attached to BQ8 analytics events — connecting what the user saw to what they picked, without either mobile app needing to know how the score was derived.

#### Main API communication contracts

| Module | Endpoint | Purpose |
|---|---|---|
| Authentication | `POST /api/v1/auth/register` | Create a user account |
| Authentication | `POST /api/v1/auth/login` | Authenticate the user and return tokens |
| Authentication | `POST /api/v1/auth/refresh` | Rotate the access/refresh token pair |
| Authentication | `POST /api/v1/auth/logout` | Revoke the current session |
| Authentication | `GET /api/v1/auth/me` | Retrieve the authenticated user |
| Inventory | `GET /api/v1/inventory` | Retrieve stored ingredients |
| Inventory | `POST /api/v1/inventory` | Add an ingredient and expiration date |
| Inventory | `PATCH /api/v1/inventory/:id` / `DELETE /api/v1/inventory/:id` | Update / deactivate an ingredient |
| BQ2 | `GET /api/v1/inventory/expiring?withinDays=3` | Find products close to expiration, backend-ordered by priority |
| BQ4 | `POST /api/v1/restaurants/search` | Obtain context-aware restaurants |
| Restaurants | `GET /api/v1/restaurants/:id` | Restaurant detail and menu |
| BQ5 | `POST /api/v1/meal-decisions/compare` | Compare cooking, walking and ordering |
| Analytics | `POST /api/v1/analytics/events` | Register recommendation interactions (idempotent via `clientEventId`) |
| BQ8 | `GET /api/v1/analytics/explanation-selection` | Obtain explanation-selection metrics (analyst role only) |

#### Standard API response

Successful responses return the resource's DTO directly at the JSON root — no `success`/`data` wrapper:

```json
{
  "items": []
}
```

#### Standard API error

```json
{
  "statusCode": 400,
  "code": "VALIDATION_ERROR",
  "message": "availableMinutes must be greater than zero",
  "timestamp": "2026-09-21T17:30:00.000Z",
  "path": "/api/v1/restaurants/search"
}
```

#### Communication rules

- All protected endpoints require a valid JWT (`Authorization: Bearer <accessToken>`).
- Request and response bodies use JSON; successful bodies have no wrapper, errors always use the shape above.
- Coordinates are sent only when a context-aware request requires them, and are never persisted alongside recommendation or analytics history.
- The API validates every DTO before invoking business logic.
- External-service credentials remain in the backend, injected via environment variables.
- Both clients use the same endpoint definitions and response models.
- Error `code` values are stable so each client can branch on them without depending on the HTTP status alone.
- Analytics events include a recommendation identifier, event type, platform and a client-generated idempotency id.

### 3. Architectural Patterns and Design Patterns

The mobile applications and backend use separate internal patterns suited to their responsibilities. The Android application uses MVVM and a Repository layer. The iOS application uses a lightweight Repository-per-feature pattern over a shared network/session core. The NestJS backend uses a modular layered architecture with Strategy and Adapter implementations.

**Diagram 3 — Internal Patterns and Responsibilities**

<img width="1402" height="982" alt="CampusMeal_cross_platform_internal_architecture drawio" src="https://github.com/user-attachments/assets/db00d3fc-94e9-4798-b3d9-74953e60b3ff" />

[Diagram 3 viewer draw.io](https://drive.google.com/file/d/1wmia730EqLAbnWl_wapi9FxYzkbFWOzm/view?usp=sharing)

**Diagram 3 justification**

Android uses Compose views, StateFlow-based ViewModels and repositories to separate rendering and state from API and cache access. SwiftUI can use feature repositories with its observable state model, while NestJS modules separate controllers, services, persistence, scoring strategies and route adapters. These boundaries make a repository or route provider replaceable and let individual business rules be checked without rewriting the screens; the Swift implementation was additionally inspected at [`702b258`](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/tree/702b258), and that revision compiled successfully for the iOS Simulator.

### 4. Architectural Pattern Assignment

| Architectural pattern | Application in CampusMeal | Responsible member | Contribution of the other members |
|---|---|---|---|
| MVVM | Organizes Android screens into UI, ViewModel and observable UI state | Juan Pablo | Reviews API state mapping and integration behavior |
| Modular layered architecture | Organizes NestJS into controllers, application services, domain rules and infrastructure adapters | Natalia | Reviews contracts according to mobile requirements |
| Repository-per-feature (iOS) | `AuthRepository`, `InventoryRepository`, `RestaurantsRepository` and `DecisionRepository` wrap the shared `APIClient`; analytics uses a dedicated tracker | Daniel: Auth and shared Network/Session; Carlos: Inventory, Restaurants, Decision and Analytics integration | [Swift PR #25](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/25), [Swift PR #26](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/26), [Swift PR #27](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/27), [Swift PR #28](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/28), [Swift PR #29](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/29), [Swift PR #30](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/30), [Swift PR #31](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/31) |
| Client-server | Connects Kotlin and Swift clients to one centralized backend | Shared | All members implement and validate their respective side of each API integration |
| REST architecture | Defines resource-based endpoints, HTTP methods, status codes and JSON contracts | Shared | All members validate the contract through integration tests |

**Android implementation note:** The reviewed Android code uses manual dependency injection through `AppContainer`, not Hilt. Session tokens are encrypted with an Android Keystore key and the ciphertext is kept in SharedPreferences; Room stores the inventory cache. These details refine the existing pattern and tactic descriptions above without changing their original text.

#### Architectural-pattern contribution evidence

- Juan Pablo contributes to the MVVM implementation by creating ViewModels, screen states and data flows for authentication, inventory, context and recommendations.
- Natalia contributes to the modular layered architecture by creating NestJS modules, controllers, services and persistence boundaries.
- Daniel contributes `AuthRepository`, the shared `Core/Network` and `Core/Session` foundations, and device location/context ([Swift PR #25](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/25), [Swift PR #26](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/26), [Swift PR #27](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/27), [Swift PR #34](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/34)).
- Carlos contributes `InventoryRepository`, `RestaurantsRepository`, `DecisionRepository`, their backend-connected SwiftUI flows, and `AnalyticsTracker` ([Swift PR #28](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/28)–[Swift PR #31](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/31)). His earlier Home and Comparison screen implementations are linked in the contribution evidence below.
- All members contribute to client-server integration through API-contract definition, test requests and end-to-end feature validation.

### 5. Design Pattern Assignment

| Design pattern | Application | Responsible member | Expected implementation evidence |
|---|---|---|---|
| Repository | Provides a stable interface between ViewModels and remote or local data sources (Android); provides the same stable interface between SwiftUI views and `APIClient` (iOS) | Juan Pablo (Android) / **Daniel and Carlos** (iOS: Auth/core and feature integrations respectively) | Repository interfaces/structs, implementations and tests on each platform |
| Strategy | Encapsulates the four independent scoring rules used to compare cook, walk and order alternatives | **Daniel** | `RecommendationStrategy` interface + `TimeFitStrategy`, `BudgetFitStrategy`, `ExpirationPriorityStrategy`, `ContextCompatibilityStrategy` (`src/recommendations/strategies/`) |
| Adapter | Converts an external walking-route provider's response into internal domain models, isolating provider credentials/DTOs from business logic | **Daniel** | `RouteProviderPort` interface + `DeterministicRouteAdapter` (local dev, no network) and `ExternalRouteAdapter` (real provider), selected via `ROUTE_PROVIDER_MODE` (`src/routes/`) |
| Observer through StateFlow / `@Observable` | Automatically updates UI when state changes | Juan Pablo (Android, StateFlow) / **Daniel** (iOS, Swift `@Observable` on `SessionManager` and `ContextStore`) | StateFlow-based ViewModels (Android); `@Observable` classes read directly by SwiftUI views (iOS) |
| Dependency Injection | Provides repositories, services, strategies and adapters to their consumers | Shared | Hilt modules on Android, NestJS providers on the backend, default-parameter injection (`apiClient: APIClient = .shared`) on iOS |

#### Strategy pattern (real code, backend)

```typescript
interface RecommendationStrategy {
  readonly explanationType: ExplanationType;
  calculate(input: RecommendationCandidateInput): RecommendationScore;
}
```

Implementations: `TimeFitStrategy`, `BudgetFitStrategy`, `ExpirationPriorityStrategy`, `ContextCompatibilityStrategy`. The recommendation service averages the four scores for the overall ranking and reports whichever strategy scored highest as the `explanationType` — the same value BQ8 later groups by.

Strategy was chosen over a single monolithic score calculation because each rule (time fit, budget fit, expiration priority, context compatibility) is a distinct, independently testable piece of business logic with its own inputs and its own notion of "good". Isolating them behind one interface means a rule can be tuned or replaced — for example, changing how heavily expiring ingredients are weighted — without touching how candidates are built or how the final ranking and tie-breaking work. It also gives BQ8 a natural, already-computed label (`explanationType`) for grouping selection rates, instead of having to re-derive "why" a recommendation won after the fact.

#### Adapter pattern (real code, backend)

```typescript
interface RouteProviderPort {
  getWalkingTimes(origin: Coordinates, destinations: Coordinates[]): Promise<RouteMatrixResult>;
}
```

The Adapter isolates the external walking-route provider's request/response shape and credentials from the rest of the backend — `RestaurantsService` and the BQ5 recommendation service only ever depend on `RouteProviderPort`, never on a specific provider's DTOs. This made it possible to develop and test the whole app against `DeterministicRouteAdapter` (a haversine-distance calculation with no network call and no API key) while keeping `ExternalRouteAdapter` ready to swap in via a single environment variable (`ROUTE_PROVIDER_MODE`) once a real provider is configured — and a provider outage degrades to `UNAVAILABLE`/`PARTIAL` route data instead of breaking the restaurant or decision endpoints.

#### Repository pattern (real code, iOS)

```swift
struct DecisionRepository {
    private let apiClient: APIClient
    init(apiClient: APIClient = .shared) { self.apiClient = apiClient }

    func compare(_ request: CompareMealOptionsRequest) async throws -> CompareMealOptionsResponse {
        let endpoint = APIEndpoint(path: "meal-decisions/compare", method: .post, body: request)
        return try await apiClient.send(endpoint)
    }
}
```

Every Swift feature (Auth, Inventory, Restaurants, Decision) has its own small repository struct instead of one shared network client scattered across views. Each repository only knows its own endpoint(s) and request/response shapes; it delegates authentication, the base URL, and the 401 refresh/retry flow entirely to the shared `Core/Network/APIClient` and `Core/Session/SessionManager`. For Carlos’s integrations, `InventoryRepository` loads expiring items for Home, `RestaurantsRepository` handles search and detail, and `DecisionRepository` requests the backend ranking. The merged code establishes these connections; the [verification checklist in section 1.5](#15-carlos-poveda--bq8-implementation-and-verification) separates source evidence from end-to-end execution.

### 6. Architectural Tactics

| Quality attribute | Tactic | Application in CampusMeal | Responsible |
|---|---|---|---|
| Security | Authentication and authorization | JWT access tokens, protected endpoints and user ownership checks | Natalia: backend validation; Juan Pablo/Daniel: secure client session handling (Room-backed on Android, Keychain-backed `SessionManager` on iOS) |
| Security | Password protection | Password hashing (Argon2id) and exclusion of password hashes from API responses | Backend team |
| Privacy | Data minimization | Exact user coordinates are used only during the request and never stored in recommendation or analytics history | Shared |
| Modifiability | Separation of concerns | UI, business rules, persistence and external integrations use separate components on every platform | Shared |
| Modifiability | Stable interfaces | Repositories, strategies and adapters communicate through defined contracts | Shared |
| Interoperability | Versioned REST API | Kotlin and Swift use `/api/v1` and the same JSON schema | Shared |
| Availability | Timeout and controlled retry | External route-provider requests have a configurable timeout (`ROUTE_PROVIDER_TIMEOUT_MS`) and fail gracefully to `UNAVAILABLE`/`PARTIAL` instead of crashing | Daniel (backend) |
| Availability | Graceful degradation | The UI presents retry and unavailable-service states when data cannot be obtained; a denied location permission falls back to manual campus selection instead of blocking the app (iOS `Feature/Context`) | Juan Pablo (Android) / Daniel (iOS) |
| Performance | Database indexing | Indexes on user, expiration date, recommendation and event timestamp | Backend team |
| Performance | Local state preservation | ViewModels retain screen state during configuration changes (Android); `@Observable` stores retain state across navigation (iOS) | Juan Pablo / Daniel |
| Testability | Dependency injection | Mock repositories, strategies and provider adapters can replace production implementations; iOS repositories default-inject `APIClient.shared` so tests can substitute a fake | Shared |
| Observability | Structured events and logs | Requests, errors and recommendation interactions use identifiers and timestamps; analytics events are idempotent via `clientEventId` | Carlos: backend storage/aggregation and iOS event generation (`AnalyticsTracker`), [Swift PR #31](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/31) and [Backend PR #14](https://github.com/ConstruccionAplicacionesMovilesGrupo24/CampusMealBack/pull/14) |

### 7. Cross-Feature Participation

| Required functionality | Juan Pablo contribution | Natalia contribution | Daniel contribution | Carlos contribution |
|---|---|---|---|---|
| Type 2 Business Question | Implements request states and BQ2 result visualization (Android) | Implements BQ4 queries, calculations and endpoint | Implements BQ5 backend | Implements iOS BQ2, BQ4 and BQ5 repositories and views ([Swift PR #28](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/28), [Swift PR #29](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/29), [Swift PR #30](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/30)) |
| Context-aware functionality | Collects location, time, budget and permission state (Android) | Validates context and applies it to restaurant filtering (backend) | Implements iOS `Feature/Context` (device location + manual campus fallback) | Implements the original Home context presentation and BQ4/BQ5 client flows; shared live context is supplied by the Context feature |
| Smart feature | — | — | Implements the BQ5 recommendation strategies (backend) | Implements `ComparisonView`, replaces local scoring with `DecisionRepository` responses, and connects selection analytics ([Swift PR #30](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/30), [Swift PR #31](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/31)) |
| Authentication | Implements registration, login and authenticated navigation (Android) | Implements credentials, password hashing, JWT and authorization (backend) | Implements iOS `AuthRepository` + Keychain-backed `SessionManager` | Reviews iOS auth UI states |
| External services | Implements loading, error and unavailable-provider UI states (Android) | — | Implements the `RouteProviderPort` adapter (backend) | Displays backend restaurant and route-provider status in iOS ([Swift PR #29](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/29)) |
| Backend-connected feature | Integrates recommendation repositories with the REST API (Android) | Implements recommendation endpoints and database persistence | Implements the iOS networking core (`Core/Network`, `Core/Session`) all features build on | Integrates inventory, restaurant search/detail, decision and analytics endpoints into iOS ([Swift PR #28](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/28)–[Swift PR #31](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/31)) |
| Analytics | Generates viewed/selected interaction events (Android) *Verified in Android `main`: `DecisionViewModel` calls `RecommendationEventReporter` for impressions and selections; the reporter POSTs to `/api/v1/analytics/events` with retry-stable `clientEventId`. The separate `NoOpAnalyticsTracker` remains for location/context events, which have no backend endpoint.* | — | — | Implements `POST analytics/events` + `GET explanation-selection` (backend, BQ8) and the iOS `AnalyticsTracker` |

> **Android `main` verification:** `CampusMealNavHost` now routes to `DecisionRoute`, which invokes the comparison use case and renders the backend ranking. `DecisionViewModel` sends one impression for each displayed recommendation and a selection event when the user chooses an option; `RecommendationEventReporter` sends both to the backend. `NoOpAnalyticsTracker` is still present for context/location events, which are separate from BQ8. This is verified from code; the Android README gives manual end-to-end steps, but this wiki edit did not run the app on a device.

### 8. Main Architectural Decisions

| Decision | Rationale |
|---|---|
| One NestJS backend | Ensures consistent business rules for Android and iOS |
| Modular monolith | Reduces deployment complexity while preserving clear module boundaries |
| PostgreSQL | Supports users, inventory, recommendations and analytics relations in one persistent database |
| REST with JSON, no envelope | Direct interoperability with Retrofit (Kotlin) and `Codable`/`URLSession` (Swift) — no generic wrapper to unwrap on either client |
| MVVM on Android / Repository-per-feature on iOS | Each platform separates UI rendering from asynchronous operations using the idiom natural to its framework |
| Backend recommendation processing | Produces the same ranking and explanation on both platforms — clients never recalculate or reorder |
| External-service adapters | Limits provider-specific code to replaceable infrastructure components |
| Analytics events | Provides measurable evidence for recommendation usage and BQ8, idempotent via `clientEventId` |
| Versioned API | Allows future contract changes while protecting existing clients |

### 9. Resulting Architecture

The proposed architecture supports all minimum Sprint 2 functionalities using a shared backend:

- Authentication is handled through the NestJS authentication module, with Keychain/Room-backed session storage on each client.
- BQ2 identifies ingredients close to expiration.
- BQ4 generates context-aware restaurant recommendations.
- BQ5 provides the smart cook–walk–order comparison via a Strategy-pattern scoring engine.
- BQ8 processes recommendation-interaction events into explanation-selection rates.
- An external walking-route service is accessed through a backend Adapter, swappable without touching business logic.
- Android and iOS consume the same API contracts and receive consistent results.
- All four team members contribute to every required architectural/design pattern and functionality area.

---

## Screenshots

Las capturas de Android provienen de la evidencia adjunta del equipo, tomada el 25 de septiembre de 2026 entre las 21:29 y las 21:48 (hora de Bogotá) en un emulador Android 16 (API 36). El [registro de evidencia de Android](README.md) relaciona cada pantalla con la llamada y el estado HTTP observados por el equipo en el backend local. Las imágenes y ese registro acompañan a esta página.
| View | Platform | Owner | Screenshot |
|---|---|---|---|
| Login | iOS | Daniel | <img width="250" alt="Login" src="https://github.com/user-attachments/assets/ff30a678-649a-47f5-990f-ec2dc85559fb" /> |
| Home | iOS | Carlos/Daniel | <img width="250" alt="Home" src="https://github.com/user-attachments/assets/c1182f1d-4356-4f82-adc7-82b3a63bfba4" /> |
| Context | iOS | Daniel | <img width="250" alt="Context" src="https://github.com/user-attachments/assets/5d0c3b21-8392-482f-97ea-0416069ec3df" /> |
| Decision (Cook/Walk/Order) | iOS | Daniel/Carlos | <img width="250" alt="Decision" src="https://github.com/user-attachments/assets/0856a782-bbec-41f8-a7a3-1ac88457ac67" /> |
| Restaurants | iOS | Daniel: original screen; Carlos: backend search/detail integration ([PR #29](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/29)) | <img width="250" alt="Restaurants" src="https://github.com/user-attachments/assets/2247aa7a-a3db-409f-b9f5-3affa65e9a61" /> |
| Login | Android | Juan Pablo/Natalia | <img width="250" alt="Android: Login" src="https://github.com/user-attachments/assets/c840236f-17ad-477b-8240-5db190235ed7" /> |
| Registro | Android | Juan Pablo/Natalia | <img width="250" alt="Android: Registro" src="https://github.com/user-attachments/assets/28a6ea51-f2e1-4651-837b-0aeb3783f701" /> |
| Inicio | Android | Juan Pablo/Natalia | <img width="250" alt="Android: Inicio" src="https://github.com/user-attachments/assets/1071434b-b0d6-4a6c-8cf2-1a49780f62f1" /> |
| Inventario: lista | Android | Juan Pablo/Natalia | <img width="250" alt="Android: Inventario: lista" src="https://github.com/user-attachments/assets/8e1fc527-9a95-4691-92a1-2e002d9d30ca" /> |
| Inventario: agregar | Android | Juan Pablo/Natalia | <img width="250" alt="Android: Inventario: agregar" src="https://github.com/user-attachments/assets/c6778b63-44ac-4866-aed0-8f29e3a18603" /> |
| Inventario: editar | Android | Juan Pablo/Natalia | <img width="250" alt="Android: Inventario: editar" src="https://github.com/user-attachments/assets/d58c974c-ba52-44e4-a120-c0f75758b581" /> |
| Inventario: consumido | Android | Juan Pablo/Natalia | <img width="250" alt="Android: Inventario: consumido" src="https://github.com/user-attachments/assets/f1684b10-a706-44bc-bcfe-71a82cbae73d" /> |
| Formulario de contexto | Android | Juan Pablo/Natalia | <img width="250" alt="Android: Formulario de contexto" src="https://github.com/user-attachments/assets/7efc8fda-7d85-4f1d-a4f1-cf27fb26b491" /> |
| Resultados de restaurantes | Android | Juan Pablo/Natalia | <img width="250" alt="Android: Resultados de restaurantes" src="https://github.com/user-attachments/assets/e21abe88-dcec-456e-8ae2-efc61877c4e1" /> |
| Detalle del restaurante | Android | Juan Pablo/Natalia | <img width="250" alt="Android: Detalle del restaurante" src="https://github.com/user-attachments/assets/67d0a5df-ea2d-4679-87f9-4c5f733343da" /> |
| Comparación Cook / Walk / Order | Android | Juan Pablo/Natalia | <img width="250" alt="Android: Comparación Cook / Walk / Order" src="https://github.com/user-attachments/assets/db51ba30-a47b-46c4-87b0-11a1f678be1f" /> |
| Alternativas: Order | Android | Juan Pablo/Natalia | <img width="250" alt="Android: Alternativas: Order" src="https://github.com/user-attachments/assets/65459e67-e5aa-4913-b58e-76c70b3d3b5c" /> |
| Selección guardada | Android | Juan Pablo/Natalia | <img width="250" alt="Android: Selección guardada" src="https://github.com/user-attachments/assets/1d9270c8-bc66-4f24-844c-855406b0d4a5" /> |
| Perfil | Android | Juan Pablo/Natalia | <img width="250" alt="Android: Perfil" src="https://github.com/user-attachments/assets/b3a7f69f-3299-46ef-af82-b7b00ee72c96" /> |
| Inventario sin conexión | Android | Juan Pablo/Natalia | <img width="250" alt="Android: Inventario sin conexión" src="https://github.com/user-attachments/assets/3c6cf3b5-0b62-48dd-954d-15e9c4f8b816" /> |

---

## List of Implemented Features

### iOS (Swift)

| Required functionality | Implementation | Responsible | Evidence |
|---|---|---|---|
| Phone sensor | GPS via `CoreLocation`, with manual campus fallback | Daniel Vargas | [Swift PR #34](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/34) |
| Type 2 Business Questions | BQ2 expiring inventory in Home, BQ4 restaurant search/detail and BQ5 backend-ranked comparison | Carlos Poveda: Swift repositories and view integration; business-question owners as listed above | [Swift PR #28](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/28), [Swift PR #29](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/29), [Swift PR #30](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/30) |
| Context-aware | Shared `ContextStore` provides device/manual location, time, budget and diet to the Home, Restaurants and Decision flows | Daniel Vargas: shared context/location; Carlos Poveda: Home foundation and BQ4/BQ5 client integration | [Swift PR #34](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/34), [Swift PR #29](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/29), [Swift PR #30](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/30) |
| Smart feature | Backend Strategy scoring; Swift displays ranked Cook/Walk/Order alternatives and explanations | Daniel Vargas: backend strategies; Carlos Poveda: Swift comparison integration and selection interaction | [Backend PR #13](https://github.com/ConstruccionAplicacionesMovilesGrupo24/CampusMealBack/pull/13), [Swift PR #30](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/30), [Swift PR #31](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/31) |
| Authentication | Login/registration, shared networking and Keychain-backed session | Daniel Vargas | [Swift PR #25](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/25), [Swift PR #26](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/26), [Swift PR #27](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/27) |
| External service | Backend route adapter; Swift restaurant results, details and route-provider status | Daniel Vargas: backend adapter; Carlos Poveda: Swift consumption and presentation | [Backend Issue #4](https://github.com/ConstruccionAplicacionesMovilesGrupo24/CampusMealBack/issues/4), [Swift PR #29](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/29) |
| Recommendation analytics | Impression and selection events linked to `recommendationId`, with a retry-stable `clientEventId`; backend BQ8 aggregation | Carlos Poveda | [Swift PR #31](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/pull/31), [Backend PR #14](https://github.com/ConstruccionAplicacionesMovilesGrupo24/CampusMealBack/pull/14) |

**Swift validation:** source inspected at [`702b258`](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/tree/702b258); the Debug build for the generic iOS Simulator succeeded on September 25, 2026. The build reported an actor-isolation warning in `InventoryRepository`'s default argument. This build check does not independently validate the runtime evidence supplied by the team. Profile is still a placeholder; the published Inventory tab is also a placeholder, while Home displays expiring items through `InventoryRepository`; analytics delivery is best-effort without a persistent offline queue. [Detailed source review and pending runtime checks](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Swift/wiki/Review-and-validation).

### Android (Kotlin)

| Required functionality | Implementation | Responsible | Evidence |
|---|---|---|---|
| Phone sensor | Foreground GPS through `FusedLocationProvider`; the context form also allows manual campus selection when location is unavailable or denied | Juan Pablo / Natalia | [Android Issue #3](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/issues/3)   |
| Type 2 Business Question | BQ2: backend-ordered inventory expiring within three days, displayed in Inventory and Home; Android supports add, edit and consume | Juan Pablo / Natalia | [Android Issue #2](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/issues/2)  [Backend Issue #3](https://github.com/ConstruccionAplicacionesMovilesGrupo24/CampusMealBack/issues/3) |
| Context-aware | BQ4: location or campus, time, budget, dietary filters and delivery preference sent to `/restaurants/search`; results and restaurant detail displayed | Juan Pablo / Natalia | [Android Issue #3](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/issues/3)  [Backend PR #11](https://github.com/ConstruccionAplicacionesMovilesGrupo24/CampusMealBack/pull/11) |
| Smart feature | BQ5: `DecisionRoute` calls `/meal-decisions/compare` and presents Cook / Walk / Order in the order returned by the backend, with scores, time, cost and explanation | Juan Pablo / Natalia | [Android Issue #4](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/issues/4)  [Backend PR #13](https://github.com/ConstruccionAplicacionesMovilesGrupo24/CampusMealBack/pull/13) |
| Authentication | Registration, login, encrypted tokens in Android Keystore-backed storage, single-flight refresh, protected navigation and logout | Juan Pablo / Natalia | [Android Issue #5](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/issues/5)  [Backend PR #9](https://github.com/ConstruccionAplicacionesMovilesGrupo24/CampusMealBack/pull/9) |
| External service | Android displays walking estimates and route-provider status returned by NestJS; `ROUTE_PROVIDER_MODE=valhalla` selects the real pedestrian matrix adapter, while deterministic mode supports offline development | Juan Pablo / Natalia (Android); Daniel (backend adapter) | [Android Issue #6](https://github.com/ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin/issues/6)   [Backend Issue #4](https://github.com/ConstruccionAplicacionesMovilesGrupo24/CampusMealBack/issues/4) |
| Recommendation analytics | BQ8 impression and selection events are sent by `RecommendationEventReporter` using a stable `clientEventId` across retries; analysts obtain aggregated rates from the backend | Natalia (Android flow); Carlos (backend BQ8) | [Backend PR #14](https://github.com/ConstruccionAplicacionesMovilesGrupo24/CampusMealBack/pull/14) |

