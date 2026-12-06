# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Microservices e-commerce app: a React (CRA) client in `client/` and independent Spring Boot 2.3 / Java 11 Maven services under `server/`. Each service is its own Maven project with its own `mvnw` — there is no parent POM or shared module. MySQL holds product/user data; Redis caches common-data API responses.

## Running

The supported path is Docker Compose from the repo root:

```bash
cp .env-sample .env        # set REACT_APP_STRIPE_PUBLISH_KEY / REACT_APP_GOOGLE_AUTH_CLIENT_ID for payment/OAuth (optional)
./start-all.sh             # recreates the external docker network `spring-cloud-microservices`, then `docker-compose up --build`
./stop-all.sh              # docker-compose down + remove network; run before rebuilding after code changes
```

Default ports (from `.env-sample`): React 3000, authentication 7000, common-data 9000, payment 9050, search-suggestion 10000, MySQL 3306, Redis 6379.

Each service's `Dockerfile-dev` builds with `mvn clean install -DskipTests` and runs `target/<service-name>.jar`. `Dockerfile-prod` + `heroku.yml` are for Heroku deployment.

### Running pieces locally (outside Docker)

Services read all config from env vars (`PORT`, `ACTIVE_PROFILE`, `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASS`, `DB_SCHEMA`, `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD`, `COMMON_DATA_SERVICE_URL`, `STRIPE_SECRET_KEY`) — see `docker-compose.yml` for which service needs which.

```bash
cd server/<service> && ./mvnw spring-boot:run      # needs the env vars above
cd server/<service> && ./mvnw test                  # only contextLoads tests exist
cd server/<service> && ./mvnw test -Dtest=ClassName#method

cd client && npm install
npm run start_dev          # CRA dev server, loads client/.env via env-cmd (copy client/.env-sample)
npm run start_docker_dev   # what the container runs (env from compose)
npm run build && npm start # production: server.js (Express) serves build/
npm test                   # react-scripts/jest; single test: npm test -- -t "name" or a file path
```

Note: `client/src/__tests__/App.test.js` is the unmodified CRA placeholder ("learn react") and does not reflect the app.

## Architecture

### Services
- **common-data-service** — the main backend: products, filters, categories, home/tab data, images. On startup (`CommonDataServiceApplication.main`) it calls `fillWithTestData()`, which, only when `ACTIVE_PROFILE=dev`, loads fixture data from `src/main/resources/fake_data/*.txt` into MySQL via `LoadFakeDataServiceImpl`. Service methods in `CommonDataServiceImpl` are `@Cacheable` in Redis; Redis connection config is profile-specific (`DevRedisConfig` / `ProdRedisConfig`).
- **authentication-service** — signup and `/authenticate` (client sends HTTP Basic header, gets back a JWT). Spring Security + `JwtRequestFilter`/`JwtUtil`. Uses `ddl-auto=create-drop`, so users are wiped on restart.
- **search-suggestion-service** — no DB. At startup it fetches `COMMON_DATA_SERVICE_URL/search-suggestion-list` and builds an in-memory prefix HashMap (with attribute permutations, `util/Permutation`). That is why it depends on common-data-service in compose. Endpoints: `/search-suggestion?q=`, `/default-search-suggestion`.
- **payment-service** — `POST /payment` creates a Stripe charge using `STRIPE_SECRET_KEY`. Stripe test card: 4242 4242 4242 4242, any future expiry, any CVV.
- **seller-account-service** — not wired into docker-compose; incomplete/unused.

Each service configures CORS itself (`CorsConfig`/`CorsConfigurer`/`CORSFilter`); some hard-code the Heroku origin, so check these when calls fail from a new origin.

Spring profile: `application.properties` sets `spring.profiles.active=${ACTIVE_PROFILE}`; `application-dev.properties` / `application-prod.properties` hold the DB/Redis/JPA differences.

### Product query format
`GET /products?q=...` and `GET /filter?q=...` take a single `q` string of `key=value` pairs separated by `::`, with comma-separated values, e.g. `q=genders=1,2::brands=3::sortby=2::page=0,16`. Keys: `genders, apparels, brands, prices, category, sortby, page, productname` (parsed in `ProductQueryHelper`; `sortby` 1=newest, 2=popularity, 3=price asc, 4=price desc). The client builds this in `client/src/helper/updateQueryString.js`. `GET /products?product_id=1,2` fetches by IDs.

### Client
- React 16 + Redux + redux-thunk + redux-form, react-router v5 (`history.js` for programmatic navigation). UI mixes Material-UI v4 and Semantic-UI.
- All API calls live in thunks in `src/actions/index.js`; axios instances per service are in `src/api/service_api.js`. Base URLs come from `REACT_APP_*_SERVICE_URL` if set, otherwise `http://localhost:${REACT_APP_*_SERVICE_PORT}` (URL wins over port). Route paths are in `src/constants/api_routes.js`.
- Reducers are combined in `src/reducers/index.js` (most screen state in `reducers/screens/commonScreenReducer.js`, filter selection in `reducers/screens/filter/`).
- Auth details and cart contents are persisted in cookies (`js-cookie`; names in `src/constants/cookies.js`), not server-side.
- Logging goes through `loglevel` (`src/logger/`).
