This page contains specifications for the data that WRC Laptimer stores for each route. This includes the stage geometry and relevant analytical data.

## Route info

There are various locations around the world which house multiple different rally routes. The locations are stored in the database in the `locations` table.

```sql
CREATE TABLE IF NOT EXISTS locations (
  id USMALLINT PRIMARY KEY,
  name TEXT
);
```

The individual routes are stored in the `routes` table.

```sql
CREATE TABLE IF NOT EXISTS routes (
  id USMALLINT PRIMARY KEY,
  name TEXT
);
```

> TODO: How is the location and route data connected?

## Heightmap

For each route, a heightmap is initialized after the first successfully completed session. The telemetry data of that session is used to initialize a heightmap with a suitable width and height. The heightmap is initialized with a 200 meter margin to the bounding box of the telemetry data of the session. These heightmaps are stored in the `heightmaps` table.

```sql
CREATE TABLE IF NOT EXISTS heightmaps (
  id USMALLINT PRIMARY KEY,
  route_id USMALLINT,
  heightmap BINARY
);
```

This table contains the highmap data as a [DuckDB blob](https://duckdb.org/docs/stable/sql/data_types/blob.html) in the following binary format:

| Chunk             | Data                                                                 |
|-------------------|----------------------------------------------------------------------|
| 4 bytes (int32)   | Map width (meters)                                                   |
| 4 bytes (int32)   | Map height (meters)                                                  |
| 4 bytes (int32)   | X offset of the map origin compared to the telemetry origin (meters) |
| 4 bytes (int32)   | Y offset of the map origin compared to the telemetry origin (meters) |
| 4 bytes (float32) | Height at (0, 0) (meters)                                            |
| 4 bytes (float32) | Height at (1, 0) (meters)                                            |
| 4 bytes (float32) | Height at (2, 0) (meters)                                            |
| etc.              |                                                                      |

### Updating the heightmap

For each point of car telemetry data received, if the surrounding heightmap points are either unset or at a higher elevation, set the height of the surrounding heightmap points to equal the `z` coordinate of the telemetry data point. Then propagate the change to the heightmap points surrounding the initial heightmap points according to the following logic, repeating the process until `HEIGHTMAP_UPDATE_DECAY ^ propagationSteps` is under `0.01`:

1. If the heightmap point is still 0, set it to equal the `z` coordinate of the telemetry data point.
2. Otherwise, set the heightmap point to `pointHeight += (vehicle_position_z - pointHeight) * (HEIGHTMAP_UPDATE_DECAY ^ propagationSteps)`.

> TODO: Improve the calculation so that the orientation of the car is taken into account.

A heightmap point should never be updated so that its location, if previously set, is higher than what it was before.

The heightmap update is done all at once at the end of every session.

## Route path

For each route, the 3D route path is stored. These points are taken at a set distance interval `ROUTE_PATH_POINT_INTERVAL`. This data is initialized after the first successfully completed session and is stored in the `route_points` table.

```sql
CREATE TABLE IF NOT EXISTS route_points (
  id USMALLINT PRIMARY KEY,
  route_id USMALLINT,
  stage_distance UINTEGER,
  x FLOAT,
  y FLOAT,
  z FLOAT,
  avg_velocity FLOAT,
  avg_acceleration FLOAT,
  avg_throttle FLOAT,
  avg_rpm FLOAT,
  avg_breaking FLOAT,
  avg_handbreak FLOAT,
  avg_gear FLOAT
);
```

The `avg_rpm` and `avg_gear` are averages of `current_value / max_value`. Both neutral and reverse gears are considered to have a current value of 0.

### Updating the route points

The telemetry data point `stage_current_distance` is used to pick two points so that the desired `stage_distance` value is between them. A distance weighted average of these points is then taken. The telemetry data of this averaged point is then added to the route point as a weighted average using `1 / (2 * leaderboardPlacement)` as the weight of the new point. `leaderboardPlacement` is the placement of the new session on the route specific all time leaderboard, with the best placement being 1. If the placement is lower than 20, no route point update is carried out.

The route point update process is done all at once at the end of every **successful** session.

## Route events

Various events are stored for the routes. These are various interesting occurrences that took place at certain points of the track, including tire damage, terminal damage, retirement, returning back to the track, rapid deceleration (collision), etc. These are stored in the `route_events` table.

```sql
CREATE TABLE IF NOT EXISTS route_events (
  id USMALLINT PRIMARY KEY,
  route_id USMALLINT,
  x FLOAT,
  y FLOAT,
  z FLOAT,
  type USMALLINT
);
```

Route events are added to the database table immediately after they have occurred.
