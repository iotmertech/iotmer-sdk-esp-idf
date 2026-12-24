# 02_telemetry

Field firmware: MQTT connect, subscribe to commands, publish telemetry.

## Code

```c
iotmer_config_t cfg = IOTMER_CONFIG_DEFAULT();
iotmer_client_t client;

iotmer_init(&client, &cfg);
iotmer_connect(&client);

iotmer_subscribe_commands(&client, on_command, NULL);
iotmer_telemetry_publish(&client, "{\"temp\":22.5,\"hum\":60}");
```

See `main/main.c` for the full connect/wait loop.

After a dropped connection the SDK waits 5 s plus a random 0–10 s before it reconnects. For a large fleet, raise `CONFIG_IOTMER_MQTT_RECONNECT_JITTER_MS` in menuconfig (IOTMER).

Broker failover is inside the SDK: one MQTT session, ordered `mqtt_endpoints`, and a return to the primary after it stays healthy. No application calls are required. Details: [MQTT failover](../../docs/sdk/esp-idf/mqtt-failover.md).

## Configure

After first provision via `01_provisioning`, leave `IOTMER_PROVISION_AUTH_CODE` empty. HTTPS is skipped when NVS holds a complete session.

## Build

```bash
idf.py set-target esp32
idf.py build flash monitor
```
