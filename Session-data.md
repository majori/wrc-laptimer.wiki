This page contains specifications for the data that WRC Laptimer stores for each session. This includes the final results of the session as well as reduced telemetry data.

## Telemetry

The telemetry data is composed of data packets sent by the game. All of the extracted data is inferred from this telemetry data.

```sql
CREATE TABLE IF NOT EXISTS telemetry (
  session_id                   INTEGER REFERENCES session(id),
  stage_current_distance       DOUBLE,
  stage_current_time           FLOAT,
  stage_previous_split_time    FLOAT,
  stage_progress               FLOAT,
  vehicle_acceleration_x       FLOAT,
  vehicle_acceleration_y       FLOAT,
  vehicle_acceleration_z       FLOAT,
  vehicle_brake                FLOAT,
  vehicle_brake_temperature_bl FLOAT,
  vehicle_brake_temperature_br FLOAT,
  vehicle_brake_temperature_fl FLOAT,
  vehicle_brake_temperature_fr FLOAT,
  vehicle_clutch               FLOAT,
  vehicle_cluster_abs          BOOLEAN,
  vehicle_cp_forward_speed_bl  FLOAT,
  vehicle_cp_forward_speed_br  FLOAT,
  vehicle_cp_forward_speed_fl  FLOAT,
  vehicle_cp_forward_speed_fr  FLOAT,
  vehicle_engine_rpm_current   FLOAT,
  vehicle_engine_rpm_idle      FLOAT,
  vehicle_engine_rpm_max       FLOAT,
  vehicle_forward_direction_x  FLOAT,
  vehicle_forward_direction_y  FLOAT,
  vehicle_forward_direction_z  FLOAT,
  vehicle_gear_index           USMALLINT,
  vehicle_gear_index_neutral   USMALLINT,
  vehicle_gear_index_reverse   USMALLINT,
  vehicle_gear_maximum         USMALLINT,
  vehicle_handbrake            FLOAT,
  vehicle_hub_position_bl      FLOAT,
  vehicle_hub_position_br      FLOAT,
  vehicle_hub_position_fl      FLOAT,
  vehicle_hub_position_fr      FLOAT,
  vehicle_hub_velocity_bl      FLOAT,
  vehicle_hub_velocity_br      FLOAT,
  vehicle_hub_velocity_fl      FLOAT,
  vehicle_hub_velocity_fr      FLOAT,
  vehicle_left_direction_x     FLOAT,
  vehicle_left_direction_y     FLOAT,
  vehicle_left_direction_z     FLOAT,
  vehicle_position_x           FLOAT,
  vehicle_position_y           FLOAT,
  vehicle_position_z           FLOAT,
  vehicle_speed                FLOAT,
  vehicle_steering             FLOAT,
  vehicle_throttle             FLOAT,
  vehicle_transmission_speed   FLOAT,
  vehicle_tyre_state_bl        USMALLINT,
  vehicle_tyre_state_br        USMALLINT,
  vehicle_tyre_state_fl        USMALLINT,
  vehicle_tyre_state_fr        USMALLINT,
  vehicle_up_direction_x       FLOAT,
  vehicle_up_direction_y       FLOAT,
  vehicle_up_direction_z       FLOAT,
  vehicle_velocity_x           FLOAT,
  vehicle_velocity_y           FLOAT,
  vehicle_velocity_z           FLOAT,
);
```

Notable things regarding this data:

- Y coordinate is up.
- `stage_current_time` is in seconds.

Telemetry data is received roughly 60 times per second, equivalent to the FPS with which the game is running. This is a lot of data and keeping it all in the database over the long term is not plausible. For that reason, separate session data is stored for long term storage.

## Session

The session result is stored to the session table. This data is used as the main entry for the session and all additional data related to the session refer to it.

```sql
CREATE TABLE IF NOT EXISTS session (
  id                        INTEGER PRIMARY KEY,
  user_id                   TEXT REFERENCES users(id),
  game_mode                 USMALLINT,
  location_id               USMALLINT,
  route_id                  USMALLINT,
  stage_length              DOUBLE,
  stage_result_status       FLOAT,
  stage_result_time         FLOAT,
  stage_result_time_penalty FLOAT,
  stage_shakedown           BOOLEAN,
  vehicle_class_id          USMALLINT,
  vehicle_id                USMALLINT,
  vehicle_manufacturer_id   USMALLINT,
);
```

## Session replay

A reduced version of the telemetry data is stored to the `replays` table. The table schema is otherwise the same, but a few columns have been dropped.

```sql
CREATE TABLE IF NOT EXISTS replays (
  session_id                   INTEGER REFERENCES session(id),
  stage_current_distance       DOUBLE,
  stage_current_time           FLOAT,
  stage_progress               FLOAT,
  vehicle_acceleration_x       FLOAT,
  vehicle_acceleration_y       FLOAT,
  vehicle_acceleration_z       FLOAT,
  vehicle_brake                FLOAT,
  vehicle_cp_forward_speed_bl  FLOAT,
  vehicle_cp_forward_speed_br  FLOAT,
  vehicle_cp_forward_speed_fl  FLOAT,
  vehicle_cp_forward_speed_fr  FLOAT,
  vehicle_engine_rpm_current   FLOAT,
  vehicle_engine_rpm_idle      FLOAT,
  vehicle_engine_rpm_max       FLOAT,
  vehicle_forward_direction_x  FLOAT,
  vehicle_forward_direction_y  FLOAT,
  vehicle_forward_direction_z  FLOAT,
  vehicle_gear_index           USMALLINT,
  vehicle_gear_index_neutral   USMALLINT,
  vehicle_gear_index_reverse   USMALLINT,
  vehicle_gear_maximum         USMALLINT,
  vehicle_handbrake            FLOAT,
  vehicle_hub_position_bl      FLOAT,
  vehicle_hub_position_br      FLOAT,
  vehicle_hub_position_fl      FLOAT,
  vehicle_hub_position_fr      FLOAT,
  vehicle_hub_velocity_bl      FLOAT,
  vehicle_hub_velocity_br      FLOAT,
  vehicle_hub_velocity_fl      FLOAT,
  vehicle_hub_velocity_fr      FLOAT,
  vehicle_left_direction_x     FLOAT,
  vehicle_left_direction_y     FLOAT,
  vehicle_left_direction_z     FLOAT,
  vehicle_position_x           FLOAT,
  vehicle_position_y           FLOAT,
  vehicle_position_z           FLOAT,
  vehicle_speed                FLOAT,
  vehicle_steering             FLOAT,
  vehicle_throttle             FLOAT,
  vehicle_transmission_speed   FLOAT,
  vehicle_tyre_state_bl        USMALLINT,
  vehicle_tyre_state_br        USMALLINT,
  vehicle_tyre_state_fl        USMALLINT,
  vehicle_tyre_state_fr        USMALLINT,
  vehicle_up_direction_x       FLOAT,
  vehicle_up_direction_y       FLOAT,
  vehicle_up_direction_z       FLOAT,
  vehicle_velocity_x           FLOAT,
  vehicle_velocity_y           FLOAT,
  vehicle_velocity_z           FLOAT
);
```

This table does not contain all of the telemetry data, but only samples taken at `SESSION_SAMPLE_INTERVAL_MS` intervals. It can be used to create a rough reconstruction of the run for visualization purposes, but should not be used for analytical purposes.
