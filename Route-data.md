This page contains specifications for the data that WRC Laptimer stores for each route. This includes the stage geometry and relevant analytical data.

## Route info

There are various locations around the world which house multiple different rally routes. The locations are stored in the database in the `locations` table.

```
CREATE TABLE IF NOT EXISTS locations (
  id USMALLINT PRIMARY KEY,
  name TEXT
);
```

The individual routes are stored in the `routes` table.

```
CREATE TABLE IF NOT EXISTS routes (
  id USMALLINT PRIMARY KEY,
  name TEXT
);
```

> TODO: How is the location and route data connected?

## Heightmap

For each stage, a heightmap is initialized after the first successfully completed session. The telemetry data of that session is used to initialize a heightmap with a suitable width and height. These heightmaps are stored in the `heightmaps` table. This table contains the highmap data in the following binary format:

| 4 bytes   | 4 bytes    | 4 bytes         | 4 bytes         | 4 bytes |
| --------- | ---------- | --------------- | --------------- | ------- |
| Map width | Map height | Height at (0,0) | Height at (1,0) | ...ect  |

The map width and height are signed 4 byte integers (int32). The height values are 4 byte floating point numbers (float32). All numbers represent measures in meters.

The initialized heightmap is initialized with a 100 meter margin to the bounding box of the telemetry data of the session.

> TODO: Figure out the offset of the (0, 0) of the heightmap to the (0, 0) of the game telemetry coordinates.
