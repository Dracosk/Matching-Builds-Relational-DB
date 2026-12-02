# Matching Builds — Relational Database

[Leer en español](README.md)

Matching Builds is a team project for a database course. It models how a user might plan a gaming PC around performance preferences and a budget. The PostgreSQL schema connects users, games, requirements, builds, hardware components, benchmarks and store offers.

The repository contains a schema and sample data for 10 tables. You can query recorded offers, estimate the cost of the components assigned to a build, and explore the hardware associated with a game's requirements. Offers are sample records. The project has no recommendation engine or live price updates.

## Authors

- Benjamin Ramos
- [Ronald Villaman (@rvvnald)](https://github.com/rvvnald)
- [Joaquin Mansilla (@Dracosk)](https://github.com/Dracosk)
- Giovanni Quezada

## Relational design

- `user_likes_games` links `users` and `games`. The performance preference depends on the user–game pair.
- `requirements` stores game profiles, including a minimum score, target resolution and target FPS when applicable. `requirements_hardware` links profiles to components.
- `build` stores configurations and `hardware_build` identifies their components. `benchmark` records measurements per component, and `offer` uses a composite key of component and store.

The project report covers conceptual and logical design and analyzes normalization through third normal form (3NF). The schema implements primary and foreign keys, domain constraints, and indexes for lookups and joins.

## Data scope

Builds can be incomplete. The cost of the listed parts does not establish hardware compatibility or confirm that they form a complete PC. Benchmarks are stored per component without identifying the game used in the test, so the recorded results cannot directly validate a specific game's performance targets.

## Model and files

```mermaid
erDiagram
    users ||--o{ user_likes_games : preferences
    games ||--o{ user_likes_games : selected
    games |o--o{ requirements : profiles
    requirements ||--o{ requirements_hardware : links
    hardware ||--o{ requirements_hardware : candidates
    users |o--o{ build : owns
    build ||--o{ hardware_build : contains
    hardware ||--o{ hardware_build : included
    hardware |o--o{ benchmark : measured
    hardware ||--o{ offer : listed
```

| File | Contents |
| --- | --- |
| [builds_schema(C3)(1).sql](builds_schema%28C3%29%281%29.sql) | Schema, constraints and indexes |
| [builds_data(2).sql](builds_data%282%29.sql) | Sample data |
| [LICENSE](LICENSE) | MIT license |

## Setup

These Bash or Zsh commands require a reachable PostgreSQL server and the `createdb` and `psql` clients. Use a new test database. The original script drops and recreates the `matching_builds` schema in the connected database. The first three lines of the file are skipped because `createdb` creates the database and `psql` connects to it explicitly.

```sh
git clone https://github.com/Dracosk/Matching-Builds-Relational-DB.git
cd Matching-Builds-Relational-DB
createdb --encoding=UTF8 --template=template0 matching_builds &&
  tail -n +4 'builds_schema(C3)(1).sql' |
  psql -X -d matching_builds -v ON_ERROR_STOP=1 --single-transaction \
    -f - -f 'builds_data(2).sql'
```

The seed data sets explicit IDs for `SERIAL` columns. If you plan to insert rows with generated IDs after loading the sample, synchronize the sequences with the existing IDs first.

## Queries

Connect with `psql -d matching_builds` and select the schema.

```sql
SET search_path TO matching_builds;
```

### 1. Lowest in-stock offer

Returns one offer per component, using the store name to break price ties. In the current sample, the AMD Ryzen 5 7600X is listed at **CLP 254,000** at SP Digital Santiago. The model allows multiple stores per component. The sample contains one offer per component.

```sql
SELECT DISTINCT ON (h.hw_id)
       h.hw_id, h.model, o.store_name, o.current_price, o.stock
FROM hardware AS h
JOIN offer AS o ON o.hw_id = h.hw_id
WHERE o.stock > 0
ORDER BY h.hw_id, o.current_price, o.store_name;
```

### 2. Build cost versus budget

Adds the cheapest in-stock offer for each part. If there are no parts or a part has no offer, the total is `NULL`. The expected result for build 1 is **CLP 1,327,000** against a **CLP 1,500,000** budget, with 7 parts and an offer for every part.

```sql
WITH best_price AS (
    SELECT hw_id, MIN(current_price) AS price
    FROM offer
    WHERE stock > 0
    GROUP BY hw_id
), build_cost AS (
    SELECT b.build_id, u.budget,
           COUNT(hb.hw_id) AS parts,
           COUNT(hb.hw_id) - COUNT(p.price) AS parts_without_offer,
           CASE WHEN COUNT(hb.hw_id) = COUNT(p.price)
                THEN SUM(p.price) END AS cost
    FROM build AS b
    LEFT JOIN users AS u ON u.user_id = b.user_id
    LEFT JOIN hardware_build AS hb ON hb.build_id = b.build_id
    LEFT JOIN best_price AS p ON p.hw_id = hb.hw_id
    WHERE b.build_id = 1
    GROUP BY b.build_id, u.budget
)
SELECT *, cost <= budget AS within_budget
FROM build_cost;
```

### 3. Hardware linked to a game

Lists the components linked to the EA Sports FC 26 profiles. The sample links the 1080p/60 FPS minimum profile to the AMD Radeon RX 7600 and the 1440p/60 FPS recommended profile to the NVIDIA RTX 4060 Ti. The FPS values are profile targets.

```sql
SELECT g.name, r.requirement_type, r.target_resolution,
       r.target_fps, h.model
FROM games AS g
JOIN requirements AS r ON r.game_id = g.game_id
JOIN requirements_hardware AS rh ON rh.req_id = r.req_id
JOIN hardware AS h ON h.hw_id = rh.hw_id
WHERE g.name = 'EA Sports FC 26'
ORDER BY r.req_id, h.model;
```
