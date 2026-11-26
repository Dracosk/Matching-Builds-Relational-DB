# Matching Builds — Base de datos relacional

[Español](#español) · [English](#english)

## Español

Matching Builds es un proyecto académico grupal de la asignatura Base de Datos. Modela el problema de armar un PC para jugar según las preferencias de rendimiento y el presupuesto de un usuario. El esquema en PostgreSQL conecta usuarios, videojuegos, requisitos, configuraciones, componentes, benchmarks y ofertas de tiendas.

El repositorio incluye el esquema y una carga de ejemplo con 10 tablas. Permite consultar precios registrados, estimar el costo de las piezas asociadas a una configuración y explorar qué hardware se vinculó a los requisitos de un juego. Las ofertas son datos de ejemplo y el modelo no incluye un recomendador ni actualizaciones en tiempo real.

### Modelo relacional

- `users` y `games` se relacionan mediante `user_likes_games`. El perfil de rendimiento depende del par usuario–juego.
- `requirements` define perfiles de juego, con puntaje mínimo, resolución y FPS objetivo cuando corresponde. `requirements_hardware` asocia esos perfiles con componentes.
- `build` registra configuraciones y `hardware_build` identifica sus piezas. `benchmark` registra mediciones por componente y `offer` identifica una oferta mediante la clave compuesta de componente y tienda.

El informe recorre el diseño conceptual, lógico y su análisis hasta tercera forma normal (3FN). El esquema implementa claves primarias y foráneas, restricciones de dominio e índices para búsquedas y joins.

Consulta el [diagrama y los archivos](#modelo-y-archivos--model-and-files), los [pasos de instalación](#instalación--setup) y los [ejemplos SQL](#consultas--queries).

### Alcance de los datos

Una configuración puede estar incompleta. El costo de las piezas registradas no valida su compatibilidad física ni garantiza que formen un PC completo. Los benchmarks se registran por componente sin identificar el juego de la prueba, por lo que un perfil de requisitos y un resultado medido no se pueden comparar directamente para un juego concreto.

## English

Matching Builds is a team project for a database course. It models how a user might plan a gaming PC around performance preferences and a budget. The PostgreSQL schema connects users, games, requirements, builds, hardware components, benchmarks and store offers.

The repository contains a schema and sample data for 10 tables. You can query recorded offers, estimate the cost of the components assigned to a build, and explore the hardware associated with a game's requirements. Offers are sample records. The project has no recommendation engine or live price updates.

### Relational design

- `user_likes_games` links `users` and `games`. The performance preference depends on the user–game pair.
- `requirements` stores game profiles, including a minimum score, target resolution and target FPS when applicable. `requirements_hardware` links profiles to components.
- `build` stores configurations and `hardware_build` identifies their components. `benchmark` records measurements per component, and `offer` uses a composite key of component and store.

The project report covers conceptual and logical design and analyzes normalization through third normal form (3NF). The schema implements primary and foreign keys, domain constraints, and indexes for lookups and joins.

See the [diagram and files](#modelo-y-archivos--model-and-files), [setup](#instalación--setup), and [SQL examples](#consultas--queries).

### Data scope

Builds can be incomplete. The cost of the listed parts does not establish hardware compatibility or confirm that they form a complete PC. Benchmarks are stored per component without identifying the game used in the test, so the recorded results cannot directly validate a specific game's performance targets.

## Modelo y archivos · Model and files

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

| Archivo / File | Contenido / Contents |
| --- | --- |
| [builds_schema(C3)(1).sql](builds_schema%28C3%29%281%29.sql) | Esquema, restricciones e índices / Schema, constraints and indexes |
| [builds_data(2).sql](builds_data%282%29.sql) | Carga de ejemplo / Sample data |
| [LICENSE](LICENSE) | Licencia MIT / MIT license |

## Instalación · Setup

**Español.** Se necesita un servidor PostgreSQL accesible y los clientes `createdb` y `psql`. Ejecuta los comandos en Bash o Zsh. Usa una base nueva de prueba. El script original elimina y vuelve a crear el esquema `matching_builds` en la base conectada. Aquí se omiten las tres primeras líneas del archivo porque `createdb` ya crea la base y `psql` se conecta a ella explícitamente.

**English.** These Bash or Zsh commands require a reachable PostgreSQL server and the `createdb` and `psql` clients. Use a new test database. The original script drops and recreates the `matching_builds` schema in the connected database. The first three lines of the file are skipped because `createdb` creates the database and `psql` connects to it explicitly.

```sh
git clone https://github.com/Dracosk/Matching-Builds-Relational-DB.git
cd Matching-Builds-Relational-DB
createdb --encoding=UTF8 --template=template0 matching_builds &&
  tail -n +4 'builds_schema(C3)(1).sql' |
  psql -X -d matching_builds -v ON_ERROR_STOP=1 --single-transaction \
    -f - -f 'builds_data(2).sql'
```

La carga asigna IDs explícitos a columnas `SERIAL`. Si vas a insertar registros con IDs automáticos después de cargar los ejemplos, sincroniza antes las secuencias con los IDs existentes.

The seed data sets explicit IDs for `SERIAL` columns. If you plan to insert rows with generated IDs after loading the sample, synchronize the sequences with the existing IDs first.

## Consultas · Queries

Conéctate con `psql -d matching_builds` y selecciona el esquema. / Connect with `psql -d matching_builds` and select the schema.

```sql
SET search_path TO matching_builds;
```

### 1. Mejor oferta con stock · Lowest in-stock offer

Devuelve una oferta por componente y desempata por nombre de tienda. Con la carga actual, el AMD Ryzen 5 7600X aparece por **254.000 CLP** en SP Digital Santiago. El modelo permite varias tiendas por componente. La muestra contiene una oferta por componente.

Returns one offer per component, using the store name to break price ties. In the current sample, the AMD Ryzen 5 7600X is listed at **CLP 254,000** at SP Digital Santiago. The model allows multiple stores per component. The sample contains one offer per component.

```sql
SELECT DISTINCT ON (h.hw_id)
       h.hw_id, h.model, o.store_name, o.current_price, o.stock
FROM hardware AS h
JOIN offer AS o ON o.hw_id = h.hw_id
WHERE o.stock > 0
ORDER BY h.hw_id, o.current_price, o.store_name;
```

### 2. Costo frente al presupuesto · Build cost versus budget

Suma la oferta con stock más barata por pieza. Si no hay piezas o falta una oferta, el costo queda en `NULL`. El resultado esperado para la configuración 1 es **1.327.000 CLP** frente a **1.500.000 CLP** de presupuesto, con 7 piezas y ninguna sin oferta.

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

### 3. Hardware asociado a un juego · Hardware linked to a game

Muestra los componentes vinculados a los perfiles de EA Sports FC 26. La muestra asocia el perfil mínimo de 1080p/60 FPS a la AMD Radeon RX 7600 y el recomendado de 1440p/60 FPS a la NVIDIA RTX 4060 Ti. Los FPS son objetivos del perfil.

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
