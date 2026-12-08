# EVision — Full Architecture, Viva Guide, and Technical Explanation

This document explains EVision in simple technical language first, then gives the deeper details needed for a project demonstration or viva.

It is based on the current repository implementation. The safest way to describe the project is:

> EVision is a decision-support system for electric-vehicle drivers. It estimates future charger occupancy, waiting time, travel cost, carbon impact, and uncertainty, then recommends three useful charging choices: fastest, balanced, and greenest.

EVision does not book a charger, take payment, control a charger, or guarantee that a charger will be free when the driver arrives.

---

## 1. The exact explanation to give the teacher

### 30-second explanation

> “EVision helps an EV driver decide where to charge. The driver gives a location and charging requirement. The system finds nearby stations, estimates their future occupancy, converts occupancy into an expected queue wait using a multi-charger queue model, adds travel time, price, and carbon information, and returns three understandable choices: fastest, balanced, and greenest. The driver can see why each option was selected instead of receiving a black-box answer.”

### One-line architecture explanation

> “The React frontend collects the driver’s request, the FastAPI backend performs forecasting, routing, queueing, and recommendation calculations, PostgreSQL/PostGIS stores structured data, and Docker runs the complete system consistently.”

### If the teacher asks what problem it solves

> “A driver may choose the nearest station and still wait a long time. EVision considers future occupancy and the driver’s priorities, so the nearest station is not automatically treated as the best station.”

### If the teacher asks what happens after clicking Recommend

> “The request goes from the browser to the backend. The backend filters nearby stations, gets a forecast for the selected arrival horizon, estimates waiting time, calculates travel, price, and carbon trade-offs, removes dominated options, labels the best remaining choices, and sends the result back to the browser.”

---

## 2. High-level architecture

```text
Driver
  |
  v
React + TypeScript frontend
  |  map, forms, tabs, charts, search, authentication state
  v
FastAPI backend (/api/v1)
  |
  +--> Station and observation data
  +--> Forecast runtime or deterministic fallback
  +--> Routing provider or haversine fallback
  +--> Erlang-C queue estimate
  +--> Price and carbon calculations
  +--> Recommendation and explanation engine
  +--> Evaluation and replay engine
  +--> Supabase identity verification
  |
  v
PostgreSQL + PostGIS
  |  stations, connectors, observations, forecasts, users, history
  v
Docker Compose
  database + backend + frontend
```

The important design idea is separation of responsibilities:

| Layer | Main job |
|---|---|
| Frontend | Collect input and present results clearly to a driver |
| API layer | Validate requests and expose stable endpoints |
| Decision engine | Perform recommendation calculations |
| Forecast layer | Estimate future occupancy and uncertainty |
| Queueing layer | Convert occupancy and charger capacity into waiting time |
| Routing layer | Estimate route distance and travel time |
| Data layer | Read scenario files, database records, or fallback data |
| Database | Persist structured station, observation, forecast, and user data |
| Docker | Start the same complete environment for every teammate |

The backend is the source of truth for decisions. The frontend does not independently invent recommendation values.

---

## 3. What happens during one driver request

1. The driver selects or enters an origin.
2. The driver chooses the forecast horizon, energy need, radius, and risk preference.
3. The frontend sends a `POST /api/v1/recommend` request.
4. The backend validates latitude, longitude, energy, radius, and horizon.
5. Candidate stations are selected within the requested search radius.
6. A route is estimated from the origin to each candidate.
7. The occupancy forecast is selected for the driver’s expected arrival time.
8. The queue model estimates expected waiting time and an uncertainty interval.
9. The backend calculates travel time, charging price, carbon scenario, and a combined decision cost.
10. Dominated choices are identified. A dominated station is worse than another station on the relevant measured dimensions.
11. Three labels are selected:
    - **Fastest:** lowest total time.
    - **Balanced:** best overall trade-off using the configured cost function.
    - **Greenest:** lowest carbon estimate, with time used as a tie-breaker.
12. The backend returns values plus explanations and assumptions.
13. The frontend displays cards, map markers, route, forecast range, queue wait, price, and carbon scenario.

This flow is deterministic for the same data, time, and settings. That makes it easier to test and explain.

---

## 4. What each part of the website is for

### Home

**Purpose:** Introduces EVision and explains the problem in simple terms.

**Driver value:** A new user understands what the application does before using the dashboard.

**Teacher sentence:**

> “The home page is the orientation page. It explains that EVision helps a driver compare charging stations using time, waiting, price, and environmental trade-offs.”

### Dashboard

**Purpose:** Main driver workflow.

**Main features:**

- OpenStreetMap view.
- Origin selection by map click or browser location.
- Search radius and energy requirement.
- Forecast horizon selection.
- Station markers coloured by predicted occupancy.
- Blue route with a white outline for visibility.
- Rider origin and selected destinations with distinct markers.
- Three recommendation cards.
- Expected waiting interval.
- Travel time, distance, price, and carbon scenario.
- Navigation link and explanation drawer.

**Driver value:** It turns several technical calculations into a practical choice.

**Teacher sentence:**

> “The dashboard is the operational screen. It shows where the driver is, what stations are nearby, what may happen when the driver arrives, and why each recommended station is useful.”

### Stations

**Purpose:** Lists stations around the selected origin.

**Main features:** station name, address, distance, charger information, availability, and links to station details.

**Driver value:** Useful when the driver wants to browse stations rather than immediately accept one recommendation.

**Teacher sentence:**

> “The stations page is a searchable directory around the driver’s current origin. It gives the raw station choices behind the recommendation.”

### Station detail

**Purpose:** Gives a focused view of one station.

**Main features:** available chargers, capacity, power, rating, distance, forecast occupancy, forecast confidence, directions, and nearby alternatives.

**Driver value:** Allows the driver to inspect a station before committing to it.

**Teacher sentence:**

> “The station detail page explains one candidate in more depth and also shows nearby alternatives, so the driver is not forced to rely on a single result.”

### Compare

**Purpose:** Compares different decision strategies using the same trip context.

**Rows include:** closest station, lowest cost, available now, typical demand, forecast only, and best overall.

**Driver value:** Shows how the answer changes when the decision rule changes. It demonstrates why “nearest” and “best overall” are not always identical.

**Teacher sentence:**

> “The compare page is a controlled comparison. Every strategy receives the same origin and station context, but each strategy uses a different rule, so we can explain the trade-off instead of hiding it.”

### Evaluation

**Purpose:** Tests the recommendation methods on replayed past decision situations.

**Main areas:** overview, regret, forecast confidence, what changed, and settings impact.

**Driver value:** This is mainly a quality and research page, not a normal driving screen. It helps us check whether the recommendation method performs better than simpler baselines.

**Teacher sentence:**

> “The evaluation page is our quality-control page. We replay earlier situations, freeze the information available at decision time, make a recommendation, then compare it with what happened later.”

### Methodology

**Purpose:** Explains how raw station information becomes a recommendation.

**Stages:**

1. Station data.
2. Occupancy forecast.
3. Queue estimate.
4. Trip cost.
5. Recommendation.

**Driver value:** Mostly trust and transparency. A driver or teacher can understand the system’s calculation chain.

**Teacher sentence:**

> “The methodology page is an explainability page. It shows the pipeline, the queueing assumptions, the decision steps, and the limits of what the system can claim.”

### Settings

**Purpose:** Stores the driver’s charging preferences.

**Main settings:** energy need, search radius, risk preference, value of time, carbon price, carbon scenario, and origin preference.

**Driver value:** The same station may be best for one driver and unsuitable for another. Settings make the recommendation personal.

**Teacher sentence:**

> “Settings allow the driver to tell EVision what matters to them. The recommendation engine then uses those values instead of applying exactly the same decision to everyone.”

### Account and login

**Purpose:** Stores user-specific preferences, favourites, and recommendation history when authentication is configured.

**Driver value:** A driver can return later without losing their settings or saved stations.

**Teacher sentence:**

> “The public dashboard remains usable without an account. Authentication is only needed for personal data such as saved preferences, favourites, and history.”

### Search

**Purpose:** Finds stations quickly from the shared header.

**Behaviour:** Fuzzy matching searches station name, address, city, and station identifier. `Ctrl+K` focuses the search field.

**Driver value:** A driver can find a known station even with a spelling mistake or an incomplete name.

---

## 5. Backend API guide

All application endpoints are under `/api/v1`. FastAPI also provides interactive documentation at `/docs` when the backend is running.

### System and provider endpoints

| Endpoint | What it does | Why it matters |
|---|---|---|
| `GET /health` | Checks database, data, model, auth, routing, and artifacts | Tells the operator whether the service is usable |
| `GET /readiness` | Reports whether startup dependencies are ready | Useful for Docker and deployment checks |
| `GET /meta` | Returns product and API metadata | Lets the frontend understand the running version |
| `GET /providers/status` | Shows routing, carbon, and data provider status | Makes external dependency failures visible |
| `GET /datasets/status` | Shows available dataset and scenario status | Explains which data source is active |
| `GET /models/status` | Shows model registry and active model information | Confirms whether a trained model or fallback is active |
| `GET /carbon-intensity` | Returns carbon scenario information | Explains the environmental number shown to the driver |

### Mapping, station, and location endpoints

| Endpoint | Input | Output | Purpose |
|---|---|---|---|
| `GET /geocode` | Search text | Matching places | Converts a typed place into coordinates |
| `GET /stations` | Origin, radius, filters | Station summaries | Lists nearby candidates |
| `GET /stations/{station_id}` | Station ID | Full station detail | Opens one station’s detail page |
| `GET /stations/{station_id}/forecast` | Station ID, horizon | q10, q50, q90 forecast | Shows expected occupancy and uncertainty |
| `GET /stations/{station_id}/reveal` | Station ID and time | Observed/revealed outcome | Used only for evaluation or explanation after a choice |
| `POST /route` | Origin and destination | Distance, duration, route geometry | Draws a route and estimates travel time |

### Recommendation endpoints

#### `POST /recommend`

This is the main decision endpoint.

Important request fields:

```json
{
  "origin": {"lat": 12.9716, "lon": 77.5946},
  "as_of": "2026-10-28T10:00:00Z",
  "forecast_horizon_h": 1,
  "energy_kwh": 20,
  "radius_km": 25,
  "max_delay_h": 0,
  "risk_kappa": 0.5,
  "value_of_time": 300,
  "carbon_price": 0,
  "carbon_scenario": "time-of-use",
  "strategy": "uncertainty_aware"
}
```

The response includes:

- active data source and model version;
- recommendation options;
- travel distance and time;
- expected wait and wait interval;
- forecast q10/q50/q90;
- price and carbon scenario;
- queue parameters;
- explanation text;
- Pareto-front and dominated-option information.

**Teacher sentence:**

> “This endpoint is the decision engine. It combines all relevant signals and returns explainable options rather than only returning a station name.”

#### `POST /recommend/compare`

Runs several strategies over the same context. It returns rows such as closest, cheapest, current availability, typical demand, forecast-only, and best overall, plus comparison metrics.

**Teacher sentence:**

> “This endpoint proves that the result depends on the decision strategy. It lets us compare a simple rule with our forecast-aware recommendation under identical conditions.”

### Queueing endpoint

#### `GET /queueing/explain`

Returns the queue parameters and expected wait for a station or occupancy input.

It exists so the user interface can explain the result instead of hiding the formula inside the recommendation endpoint.

**Teacher sentence:**

> “This endpoint exposes the waiting-time calculation separately so that the queue estimate can be inspected and explained.”

### Evaluation endpoints

| Endpoint | Meaning |
|---|---|
| `GET /evaluation/runs` | Lists available evaluation runs |
| `GET /evaluation/runs/{run_id}` | Returns overall metrics for one run |
| `GET /evaluation/runs/{run_id}/regret` | Compares recommendation regret by strategy |
| `GET /evaluation/runs/{run_id}/uncertainty` | Shows forecast interval behaviour |
| `GET /evaluation/runs/{run_id}/ablation` | Shows the effect of removing components |
| `GET /evaluation/runs/{run_id}/sensitivity` | Shows how settings affect results |
| `GET /evaluation/cross-city` | Compares results across pilot cities |

**Teacher sentence:**

> “These endpoints are for testing the system, not for the driver’s normal trip. They help us measure whether the method behaves consistently and whether each component adds value.”

### Insights endpoint

#### `GET /insights/utilisation`

Returns station utilisation rankings and summary metrics for a selected city.

It is an operator or analysis view. It is currently available through the API even though the Insights item was removed from the main navigation for simplification.

### User endpoints

| Endpoint | Purpose |
|---|---|
| `GET /users/me` | Reads the authenticated profile |
| `PATCH /users/me` | Updates display information |
| `GET/PATCH /users/me/preferences` | Reads or saves charging preferences |
| `GET /users/me/favourites` | Lists saved stations |
| `POST /users/me/favourites` | Saves a station |
| `POST/DELETE /users/me/favourites/{station_id}` | Adds or removes one saved station |
| `DELETE /users/me/favourites` | Removes all saved stations |
| `GET/POST /users/me/recommendation-history` | Reads or stores recommendation history |
| `DELETE /users/me/recommendation-history/{history_id}` | Removes one history item |
| `DELETE /users/me` | Deletes stored profile data |

These routes are protected by the authenticated user identity. One user cannot read another user’s saved data.

---

## 6. Forecasting explained simply

The forecast answers:

> “If the driver reaches this station after the selected number of hours, how occupied might it be?”

For every station and horizon, EVision returns three values:

- **q10:** a lower plausible occupancy;
- **q50:** the middle estimate;
- **q90:** an upper plausible occupancy.

The range is more honest than showing one exact number. A wide range means more uncertainty.

### Forecast inputs

The model uses time, station, and historical behaviour features, including:

- cyclic hour and day-of-week features;
- weekend indicator;
- station capacity and power;
- location and city code;
- occupancy lags at 1, 2, 3, 6, 12, 24, and 168 hours;
- rolling six-hour mean and variation;
- price, charging duration, and energy volume.

The most important safety rule is that features only use information that would have been available at the decision time. Future occupancy is not allowed to leak into the prediction.

### Why XGBoost?

The project uses XGBoost when the optional model artifact is available.

Simple teacher answer:

> “We chose XGBoost because our data is structured table data: time features, station properties, previous occupancy, price, and energy values. XGBoost is strong on this kind of mixed tabular data, captures non-linear relationships, trains efficiently, and is easier to reproduce than a large deep-learning model for our dataset size.”

Deeper answer:

- It handles non-linear interactions such as “rush hour + small station + high recent occupancy.”
- It works well on small and medium-sized tabular datasets.
- It does not require all variables to be on the same scale.
- It supports deterministic training with a fixed seed.
- Separate quantile models can estimate lower, middle, and upper forecast values.
- It is easier to inspect and explain than an unnecessarily large neural network.
- It is not claimed to be universally superior. It is appropriate for this project’s data and scope.

### Why not LSTM or another deep model?

> “An LSTM could be useful with a much larger, dense, continuously updated time series. Our project needs a reproducible tabular model with station metadata, lag features, and clear evaluation. XGBoost gives a strong and practical baseline without adding unnecessary complexity.”

### Fallback behaviour

XGBoost is optional at runtime. If the model wheel or artifact is unavailable, EVision uses a deterministic forecast fallback based on replay/history rules. This keeps the application runnable, but the UI and presentation must clearly describe the active data/model source.

---

## 7. Queueing model explained simply

The queue model answers:

> “Given the predicted occupancy, number of chargers, and average charging-session time, how long might the driver wait?”

The implementation uses an M/M/c-style Erlang-C calculation with practical safety limits.

### Variables

- `c` = number of chargers or service points.
- `τ` = average charging-session time in hours.
- `a` = offered load, capped below full capacity for stability.
- `λ = a / τ` = estimated arrival rate per hour.
- `ρ = a / c` = utilisation ratio.
- `P_wait` = probability that an arriving driver has to wait.

The wait formula used by the implementation is:

```text
Wq = P_wait × τ / (c − a)
```

The code calculates `P_wait` using the Erlang-C relationship and then converts hours to minutes.

### Important safeguards

- Charger count is never allowed to be less than one.
- Session time is clamped to a practical range.
- Offered load is capped below full capacity to avoid division by zero.
- The displayed wait is capped at 60 minutes so an unstable scenario does not create an unusable number.
- A saturated station is explicitly marked as saturated.
- q10 and q90 forecasts are also converted into a wait interval.

### Teacher sentence

> “The formula is a standard multi-server queueing approximation. It treats chargers as parallel service points, uses forecast occupancy as the offered load, and estimates the chance and duration of waiting. It is an expected value, not a promise.”

### What the model does not claim

- It does not observe a live queue unless a live provider is connected.
- It does not know individual driver behaviour perfectly.
- It does not guarantee a charger will be free on arrival.
- It is an estimate for decision support.

---

## 8. Recommendation logic

Each candidate receives calculated values for:

- route distance;
- route travel time;
- forecast occupancy;
- expected queue wait;
- wait uncertainty interval;
- charging price;
- carbon scenario;
- total trip time;
- combined/generalised cost.

The engine uses the driver’s settings, including value of time, carbon price, risk preference, energy need, and search radius.

### Pareto filtering

A station is dominated if another station is no worse on all relevant dimensions and strictly better on at least one. Removing dominated candidates makes the choices easier to understand.

### Three recommendation labels

1. **Fastest:** minimises expected total time.
2. **Balanced:** minimises the combined decision cost.
3. **Greenest:** minimises carbon impact, using time as a tie-breaker.

The three labels are intentionally different. The system does not pretend that one number represents every driver’s priorities.

---

## 9. Database model

The database is PostgreSQL with PostGIS. PostGIS adds geographic point and distance support.

### Main tables

| Table | Important columns | Meaning |
|---|---|---|
| `cities` | `id`, `slug`, `name`, `aliases`, `boundary_geojson` | Pilot city definitions |
| `stations` | `id`, `city_id`, `external_id`, `name`, `address`, `capacity`, `rated_power_kw`, `geography`, `provider` | Charging station master data |
| `station_connectors` | `station_id`, `connector_type`, `quantity`, `power_kw` | Connector types and charger capability |
| `station_observations` | `station_id`, `observed_at`, `occupied_count`, `occupancy_rate`, `duration_h`, `volume_kwh`, prices | Historical or imported station observations |
| `weather_observations` | `city_id`, `observed_at`, temperature, precipitation, humidity | Weather features for forecasting |
| `station_edges` | station IDs, distance | Optional station-to-station geographic relationships |
| `forecasts` | station ID, `as_of`, horizon, `q10`, `q50`, `q90`, model version | Stored forecasts and uncertainty bands |
| `ingestion_runs` | source, source hash, metadata, created time | Tracks data imports and reproducibility |
| `model_registry` | model version, type, hashes, metrics, artifact URI, library versions | Records which model was trained and how |
| `user_profiles` | user ID, email, display name | Authenticated profile identity |
| `user_preferences` | user ID, energy, radius, risk, carbon, origin | Personal recommendation settings |
| `favourite_stations` | user ID, station ID, created time | Saved station relationships |
| `recommendation_history` | user ID, request JSON, response JSON, data source | Past recommendations for the user |
| `evaluation_runs` | run ID and run metadata | Evaluation experiment records |
| `evaluation_metrics` | run ID, strategy, metric values | Aggregate evaluation measurements |
| `evaluation_decisions` | run ID, time step, strategy, decision and outcome data | Per-decision replay results |
| `evaluation_ablations` | experiment and component results | Measures the value of removing a component |
| `evaluation_sensitivities` | setting changes and outcomes | Measures sensitivity to user settings |

### Example relationship

```text
city 1 ---- many stations
station 1 ---- many connectors
station 1 ---- many observations
station 1 ---- many forecasts
user 1 ---- 1 preference record
user many ---- many stations through favourites
user 1 ---- many recommendation history records
evaluation run 1 ---- many metrics and decisions
```

### What is a row and what is a column?

> “A row is one record, such as one station or one observation at one time. A column is one property of that record, such as station name, capacity, occupancy rate, or timestamp.”

For example, one `station_observations` row means:

> “At this exact time, this station had this occupied count and this occupancy rate.”

---

## 10. Data sources and datasets

EVision supports several data paths:

1. **Karnataka scenario files:** station and observation files used by the replay scenario.
2. **Database catalogue:** imported station metadata, including Open Charge Map-style records.
3. **Research adapters:** readers for UrbanEV and CHARGED-style research datasets.
4. **Deterministic replay fallback:** generated by the repository when scenario artifacts are unavailable, so the application can still run consistently.
5. **Optional external providers:** routing and carbon providers when configured.

The project should be described honestly:

> “The current application is a decision-support prototype using a reproducible research/replay scenario, with optional provider and model integrations. It is not claiming live occupancy telemetry for every station.”

### UrbanEV-style data

The adapter expects station information and hourly occupancy data. It is useful for learning occupancy behaviour, but reference data may be zone-aggregated and may not represent Karnataka directly.

### CHARGED-style data

The adapter expects station, charging-duration, and weather files. Duration information can be converted into an occupancy-related proxy when direct occupancy is unavailable.

### Why replay data?

Replay data allows a fair experiment. At decision time, EVision sees only the information available then. Future information is revealed only after the simulated decision. This prevents accidentally using the answer while pretending to predict it.

---

## 11. How research becomes implementation

The research idea is translated into software in this order:

1. Research papers and specifications identify occupancy forecasting, uncertainty, queueing, routing, and evaluation as the important components.
2. Station and observation schemas store the required variables.
3. Leakage-safe feature construction creates lag and rolling features.
4. XGBoost or a deterministic fallback predicts occupancy ranges.
5. Conformal calibration widens intervals when validation shows that raw intervals are too narrow.
6. Erlang-C converts occupancy and charger capacity into waiting-time estimates.
7. Routing adds distance and travel-time cost.
8. Carbon and price scenarios add environmental and monetary trade-offs.
9. Pareto filtering and labelled strategies create understandable recommendations.
10. Replay evaluation measures regret, interval coverage, and strategy differences.

This is why the system is more than a map: the map is the visual interface, while the decision chain is the actual project contribution.

---

## 12. Evaluation explained simply

Evaluation asks:

> “If EVision had been used in earlier situations, how good would its choice have been compared with simpler choices?”

The replay process:

1. Select a historical/replay timestamp.
2. Hide future occupancy from the recommendation engine.
3. Ask each strategy to choose a station.
4. Reveal the later outcome.
5. Calculate the cost of the chosen decision.
6. Compare it with the best available result.

### Regret

Regret is the extra cost of a decision compared with the best choice that could be known after the outcome.

Simple example:

```text
Chosen station cost:  ₹40
Best later-known cost: ₹30
Regret:              ₹10
```

Lower regret is better.

### Forecast coverage

Coverage asks whether the actual later occupancy falls inside the predicted q10–q90 range. It is not a score that should always be 100%.

> “A coverage value near the chosen target means the interval is behaving as intended. A value below target means the interval may be too narrow; a value above target may mean it is conservative and too wide.”

The current implementation reports a past-only calibration check. It is based on held-out replay checks, not on a claim that the model is perfect.

---

## 13. Docker and deployment explanation

Docker Compose starts three connected services:

```text
PostGIS database : internal port 5432, exposed locally as 5433
FastAPI backend  : http://localhost:8000
React frontend   : http://localhost:5173
```

The backend waits for the database, applies migrations, and starts the API. The frontend calls the backend through the configured API URL.

### Teacher sentence

> “We use Docker so every teammate runs the same database, backend, frontend, dependencies, and startup order. It reduces the ‘works on my machine’ problem.”

### Normal startup

```text
docker compose up --build
```

Then open:

- Frontend: `http://localhost:5173`
- API documentation: `http://localhost:8000/docs`
- Health check: `http://localhost:8000/api/v1/health`

### Why the backend can still run without optional artifacts

The backend can use a deterministic replay store and fallback forecast runtime when trained model or scenario artifacts are not present. This improves portability, but the active source should be checked through the health, dataset, and model status endpoints.

---

## 14. Authentication explanation

Supabase is used for authentication and identity. The application separates:

- public decision support, which can be used without logging in;
- personal features, which require an authenticated user.

Personal features include preferences, favourites, and recommendation history.

The backend should never receive or expose the Supabase service-role secret in the frontend. The frontend uses the public anon key; the backend verifies the user identity and protects user-specific records.

If authentication is not configured in an environment, the dashboard can still be public, but login and personal storage cannot work. This is an environment configuration problem, not a recommendation algorithm problem.

---

## 15. Questions the teacher may ask — simple answers

### What is the main innovation?

> “We combine occupancy forecasting, uncertainty, queue estimation, route cost, price, and carbon trade-offs into an explainable charging recommendation.”

### Is this a navigation app?

> “It can open directions, but routing is not the main product. The main product is deciding which charger is worth going to before the driver travels there.”

### Is the station availability live?

> “Not necessarily. The application supports provider integrations, but the current replay/scenario path is clearly labelled as a reproducible estimate. We do not claim live telemetry unless a live provider is connected.”

### Is the data fabricated?

> “Some environments use a deterministic replay or reference scenario because live charger feeds are not universally available. It is reproducible test data, not random values. The system also supports imported station metadata and provider integrations. We label the data source rather than pretending it is live.”

### Will the values change over time?

> “They change when the input time, origin, horizon, station data, preferences, or provider data changes. A fixed replay seed gives stable values for testing; it is intentionally stable so that experiments can be repeated.”

### Why is a 75% forecast coverage not bad?

> “Coverage is not a leaderboard score. It tells us how often the actual value fell inside the forecast interval. We compare it with a target such as 80%. It is useful because it tells us whether the uncertainty range is too optimistic or too conservative.”

### Why use q10, q50, and q90 instead of one forecast?

> “One value hides uncertainty. Three quantiles show a middle estimate and a plausible lower and upper range, which is safer for a driver.”

### What is calibration?

> “Calibration checks whether the forecast range contains the later observed value as often as it should. If the range is too narrow, calibration widens it using past validation errors.”

### Why XGBoost?

> “Our inputs are structured table features and lag values. XGBoost handles non-linear interactions well, works efficiently on this data size, and is reproducible. A deep model would add complexity without being justified by our current dataset.”

### Why not use only the nearest charger?

> “The nearest charger can have a long queue. EVision measures the combined effect of travel time and expected waiting time.”

### Why do you show three recommendations?

> “Drivers have different priorities. One may value time, another money, and another lower carbon impact. Fastest, balanced, and greenest make those trade-offs visible.”

### What is the queue formula?

> “It is an Erlang-C style multi-server queue estimate. Chargers are parallel service points, occupancy represents offered load, and the formula estimates the probability and expected duration of waiting. We cap unstable values and label them as estimates.”

### Does a high occupancy always mean a high wait?

> “Usually it increases the expected wait, but capacity and average charging duration also matter. A station with more chargers can handle more load than a small station at the same occupancy percentage.”

### What is regret?

> “Regret is the extra decision cost compared with the best option that became known after the outcome. Lower regret means the strategy made a decision closer to the best later-known decision.”

### How do you prevent data leakage?

> “Features are built from data available at the decision timestamp. We split data chronologically and reveal future observations only after the simulated decision.”

### Why do you need an evaluation page?

> “The dashboard shows what the system recommends. The evaluation page checks whether the method is useful across replayed situations instead of judging it from one screenshot.”

### Why four cities?

> “They give geographic variation within the Karnataka pilot scenario while keeping the first experiment manageable and reproducible.”

### What happens if the route provider fails?

> “The backend can use a fallback distance calculation. The response indicates the route source, so the result is not silently presented as an exact provider route.”

### What happens if XGBoost is unavailable?

> “The application uses a deterministic forecast fallback so the workflow remains available. The model status endpoint identifies the active model or fallback.”

### Why use PostGIS?

> “Stations and driver origins are geographic points. PostGIS lets us store those points and perform geographic filtering and distance operations efficiently.”

### Why use Docker?

> “It packages the database, API, frontend, dependencies, migrations, and startup order so the team can run one consistent system.”

### Does EVision guarantee a free charger?

> “No. It gives an expected decision-support estimate. A live provider would improve the result, but a forecast cannot guarantee future availability.”

### Does EVision control chargers or payments?

> “No. Booking, payment, hardware control, and guaranteed reservations are outside the project scope.”

### What would you improve next?

> “The next practical improvements would be continuous live station feeds, better city-level training data, online monitoring of forecast calibration, and integration with authenticated navigation or booking providers.”

---

## 16. Likely deeper cross-questions

### Why does the backend calculate recommendations instead of the frontend?

Keeping decisions in the backend gives one trusted implementation, protects business logic, allows other clients to use the API, and prevents different screens from calculating different answers.

### Why return explanations from the backend?

The explanation is based on the same numbers used for the decision. Generating it beside the calculation reduces the risk that the UI explains a different result.

### Why use a risk parameter?

Some drivers prefer a stable, low-risk option even if it is slightly slower. The risk parameter lets the engine penalise uncertainty rather than using only the middle forecast.

### What does a carbon scenario mean?

It is an explicit assumption about the carbon intensity applied to the charging energy. It is not a live measurement of the exact electricity used by a specific charger unless a matching provider is connected.

### Why does the system use a fallback?

The fallback improves development and demonstration reliability. The application can start without a trained model artifact or unavailable external provider, while status endpoints expose what is active.

### What is the difference between a model and a replay?

A model learns a relationship from features and past observations. A replay runs a fixed experiment over earlier time points so strategies can be compared fairly.

### Why chronological splitting?

Random splitting could place future observations in training data while testing earlier observations. Chronological splitting better represents real deployment.

### What is a model registry?

It is a record of model version, feature data hash, split information, metrics, library versions, and artifact location. It makes a trained result traceable and reproducible.

### What is an ablation test?

An ablation removes one component, such as uncertainty or forecast information, and compares the result with the full system. It helps show whether that component actually contributes value.

### What is sensitivity analysis?

It changes one user setting, such as energy need or risk preference, and observes how recommendations and metrics change. It tests whether the system responds logically to user priorities.

### What is the biggest limitation?

The quality of the recommendation is limited by the quality and freshness of station occupancy data. A sophisticated algorithm cannot guarantee accuracy if the input does not represent current reality.

---

## 17. Presentation demo sequence

Use this order during the demonstration:

1. Open the dashboard.
2. Explain that the map is the driver’s starting point.
3. Select an origin.
4. Change the horizon or radius.
5. Point out the distinct marker colours and the route.
6. Open the three recommendation cards.
7. Explain time, wait interval, price, and carbon scenario.
8. Open “Why?” to show that the answer is explainable.
9. Open Compare to show alternative strategies.
10. Open Evaluation to show that the method is tested by replay.
11. Open Methodology to show the five-stage pipeline and queue model.
12. Open Settings to show how the driver’s priorities affect the result.
13. If asked about data freshness, open `/api/v1/health`, `/datasets/status`, or `/models/status` and explain the active source honestly.

### Strong closing statement

> “The important point is that EVision does not simply mark the nearest charger. It combines where the driver is, when they will arrive, what the station may look like then, how long a queue may form, and what the driver values. It then gives three explainable choices and shows the assumptions behind them.”

---

## 18. Glossary

| Term | Simple meaning |
|---|---|
| API | A defined way for one software part to request something from another |
| Backend | Server-side code that validates requests and performs calculations |
| Frontend | The browser interface the driver sees |
| Forecast | An estimate of a future value |
| Quantile | A point that describes a position in a possible range |
| q10/q50/q90 | Lower, middle, and upper forecast estimates |
| Calibration | Checking whether uncertainty ranges behave as expected |
| Queue | Drivers waiting for available charging service |
| Erlang-C | A queueing formula for waiting probability in a multi-server system |
| Utilisation | How much of the station’s capacity is being used |
| Regret | Extra cost compared with the best later-known option |
| Replay | Re-running a past situation as a controlled experiment |
| Data leakage | Accidentally using future information while predicting the past |
| Pareto front | Options where no option is clearly better on every important measure |
| PostGIS | PostgreSQL extension for geographic data |
| Supabase | Authentication and hosted backend services used for identity |
| Docker | Packaging and running software services consistently |
| XGBoost | A tree-based machine-learning library suited to structured data |

---

## 19. Source files worth showing during a technical explanation

| Topic | Repository file |
|---|---|
| API routes and application wiring | `backend/app/main.py` |
| Request and response contracts | `backend/app/schemas.py` |
| Recommendation logic | `backend/app/decision.py` |
| Queue calculation | `backend/app/decision.py` |
| Forecast baseline and XGBoost wrapper | `backend/app/forecasting.py` |
| Leakage-safe features and time split | `backend/app/ml_features.py` |
| Training and calibration | `backend/app/ml_training.py` |
| Replay evaluation | `backend/app/evaluation.py` |
| Deterministic scenario data | `backend/app/replay.py` |
| Database tables | `backend/app/models.py` |
| Database creation | `backend/migrations/versions/0001_initial.py` |
| Frontend route map | `frontend/src/main.tsx` |
| Frontend API client | `frontend/src/api.ts` |
| Dashboard workflow | `frontend/src/live-dashboard.tsx` |
| Docker services | `docker-compose.yml` |
| Product scope | `docs/product/requirements.md` |
| Architecture overview | `docs/architecture/system-architecture.md` |
| Traceability | `docs/traceability.md` |

---

## 20. Final honest summary

EVision is best presented as an explainable EV charging decision-support prototype with a production-shaped architecture. Its strongest points are:

- it combines several real decision factors instead of only using distance;
- it exposes uncertainty instead of pretending forecasts are exact;
- it uses a recognised multi-server queueing approach;
- it prevents future information leakage during replay evaluation;
- it compares multiple strategies;
- it provides a reproducible backend and Docker deployment;
- it keeps the calculation chain explainable to a driver and a teacher.

Its honest limitations are:

- current replay/scenario data is not the same as universal live telemetry;
- forecasts are estimates, not guarantees;
- external routing, carbon, and authentication services depend on environment configuration;
- the fallback path is useful for reliability but is not a substitute for continuously refreshed real-world occupancy data.

That honesty is a strength during questioning: the project clearly distinguishes what it calculates, what it estimates, and what it does not claim.
