# Matching Builds — Base de datos relacional

[Read in English](README.en.md)

Matching Builds es un proyecto académico grupal de la asignatura Base de Datos. Modela el problema de armar un PC para jugar según las preferencias de rendimiento y el presupuesto de un usuario. El esquema en PostgreSQL conecta usuarios, videojuegos, requisitos, configuraciones, componentes, benchmarks y ofertas de tiendas.

El repositorio incluye el esquema y una carga de ejemplo con 10 tablas. Permite consultar precios registrados, estimar el costo de las piezas asociadas a una configuración y explorar qué hardware se vinculó a los requisitos de un juego. Las ofertas son datos de ejemplo y el modelo no incluye un recomendador ni actualizaciones en tiempo real.

## Autores

- Benjamin Ramos
- [Ronald Villaman (@rvvnald)](https://github.com/rvvnald)
- [Joaquin Mansilla (@Dracosk)](https://github.com/Dracosk)
- Giovanni Quezada

## Modelo relacional

- `users` y `games` se relacionan mediante `user_likes_games`. El perfil de rendimiento depende del par usuario–juego.
- `requirements` define perfiles de juego, con puntaje mínimo, resolución y FPS objetivo cuando corresponde. `requirements_hardware` asocia esos perfiles con componentes.
- `build` registra configuraciones y `hardware_build` identifica sus piezas. `benchmark` registra mediciones por componente y `offer` identifica una oferta mediante la clave compuesta de componente y tienda.

El informe recorre el diseño conceptual, lógico y su análisis hasta tercera forma normal (3FN). El esquema implementa claves primarias y foráneas, restricciones de dominio e índices para búsquedas y joins.

## Alcance de los datos

Una configuración puede estar incompleta. El costo de las piezas registradas no valida su compatibilidad física ni garantiza que formen un PC completo. Los benchmarks se registran por componente sin identificar el juego de la prueba, por lo que un perfil de requisitos y un resultado medido no se pueden comparar directamente para un juego concreto.

## Modelo y archivos

```mermaid
erDiagram
    users ||--o{ user_likes_games : preferencias
    games ||--o{ user_likes_games : selección
    games |o--o{ requirements : perfiles
    requirements ||--o{ requirements_hardware : vínculo
    hardware ||--o{ requirements_hardware : candidatos
    users |o--o{ build : propietario
    build ||--o{ hardware_build : piezas
    hardware ||--o{ hardware_build : incluido
    hardware |o--o{ benchmark : mediciones
    hardware ||--o{ offer : ofertas
```

| Archivo | Contenido |
| --- | --- |
| [builds_schema(C3)(1).sql](builds_schema%28C3%29%281%29.sql) | Esquema, restricciones e índices |
| [builds_data(2).sql](builds_data%282%29.sql) | Carga de ejemplo |
| [LICENSE](LICENSE) | Licencia MIT |

## Instalación

Se necesita un servidor PostgreSQL accesible y los clientes `createdb` y `psql`. Ejecuta los comandos en Bash o Zsh. Usa una base nueva de prueba. El script original elimina y vuelve a crear el esquema `matching_builds` en la base conectada. Aquí se omiten las tres primeras líneas del archivo porque `createdb` ya crea la base y `psql` se conecta a ella explícitamente.

```sh
git clone https://github.com/Dracosk/Matching-Builds-Relational-DB.git
cd Matching-Builds-Relational-DB
createdb --encoding=UTF8 --template=template0 matching_builds &&
  tail -n +4 'builds_schema(C3)(1).sql' |
  psql -X -d matching_builds -v ON_ERROR_STOP=1 --single-transaction \
    -f - -f 'builds_data(2).sql'
```

La carga asigna IDs explícitos a columnas `SERIAL`. Si vas a insertar registros con IDs automáticos después de cargar los ejemplos, sincroniza antes las secuencias con los IDs existentes.

## Consultas

Conéctate con `psql -d matching_builds` y selecciona el esquema.

```sql
SET search_path TO matching_builds;
```

### 1. Mejor oferta con stock

Devuelve una oferta por componente y desempata por nombre de tienda. Con la carga actual, el AMD Ryzen 5 7600X aparece por **254.000 CLP** en SP Digital Santiago. El modelo permite varias tiendas por componente. La muestra contiene una oferta por componente.

```sql
SELECT DISTINCT ON (h.hw_id)
       h.hw_id, h.model, o.store_name, o.current_price, o.stock
FROM hardware AS h
JOIN offer AS o ON o.hw_id = h.hw_id
WHERE o.stock > 0
ORDER BY h.hw_id, o.current_price, o.store_name;
```

### 2. Costo frente al presupuesto

Suma la oferta con stock más barata por pieza. Si no hay piezas o falta una oferta, el costo queda en `NULL`. El resultado esperado para la configuración 1 es **1.327.000 CLP** frente a **1.500.000 CLP** de presupuesto, con 7 piezas y ninguna sin oferta.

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

### 3. Hardware asociado a un juego

Muestra los componentes vinculados a los perfiles de EA Sports FC 26. La muestra asocia el perfil mínimo de 1080p/60 FPS a la AMD Radeon RX 7600 y el recomendado de 1440p/60 FPS a la NVIDIA RTX 4060 Ti. Los FPS son objetivos del perfil.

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
