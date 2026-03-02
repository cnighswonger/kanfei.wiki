# Spray Advisor

Spray Advisor helps determine spray windows using weather constraints, forecast context, and optional AI enhancements.

## Core Engine

Primary logic: `backend/app/services/spray_engine.py`  
API layer: `backend/app/api/spray.py`

The engine evaluates constraints such as:
- rain-free window
- max wind / gust conditions
- temperature range
- optional humidity bounds

## Forecast Source and Caching

The spray engine fetches hourly forecast data (Open-Meteo) and caches it in-memory with a short TTL for repeated evaluations.

## Product Model

Products can be:
- preset (seeded defaults)
- user-created custom products

Typical product fields include:
- `rain_free_hours`
- `max_wind_mph`
- `min_temp_f` / `max_temp_f`
- optional humidity limits
- notes/category metadata

## Scheduling and Evaluations

You can create planned spray schedules, run evaluations, and store outcomes.

Key capabilities:
- quick go/no-go check for a product
- evaluate a schedule against current/forecast conditions
- update schedule status (`pending`, `completed`, `cancelled`)
- log post-application outcome feedback

## API Endpoints

Products:
- `GET /api/spray/products`
- `POST /api/spray/products`
- `PUT /api/spray/products/{id}`
- `DELETE /api/spray/products/{id}`
- `POST /api/spray/products/reset-presets`

Schedules:
- `GET /api/spray/schedules`
- `POST /api/spray/schedules`
- `DELETE /api/spray/schedules/{id}`
- `PUT /api/spray/schedules/{id}/status`
- `POST /api/spray/schedules/{id}/evaluate`

Conditions and outcomes:
- `POST /api/spray/evaluate`
- `GET /api/spray/conditions`
- `POST /api/spray/schedules/{id}/outcome`
- `GET /api/spray/outcomes`
- `GET /api/spray/products/{id}/outcomes`
- `GET /api/spray/products/{id}/stats`

## Configuration Keys

Feature toggles:
- `spray_enabled`
- `spray_ai_enabled`

Related nowcast keys are used when AI context is enabled.

## Frontend

Main UI page: `frontend/src/pages/Spray.tsx`.

The page includes:
- current condition strip
- product CRUD
- schedule management
- go/no-go badges and constraint-level detail
- outcome tracking
