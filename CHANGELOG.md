# Changelog

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versions track `components/iotmer/idf_component.yml`.

## [Unreleased]

## [0.3.7] - 2026-12-24

### Changed

**iotmer**

- MQTT reconnects now wait `reconnect_delay_ms` plus a random 0–`CONFIG_IOTMER_MQTT_RECONNECT_JITTER_MS` (default 10000). Before, every device waited exactly the same time, so a broker restart brought the whole fleet back at once. With default settings a device now returns after 5–15 s instead of 5 s. The random part also applies on top of the auth-failure backoff. Set the option to `0` for the previous behaviour.
- Version **0.3.7**. ESP-IDF requirement stays `>=6.0.0,<6.2.0`. Registry pins unchanged: `espressif/cjson` `1.7.19~2`, `espressif/mqtt` `1.0.0`, `espressif/zlib` `1.3.2`.
- Install snippets and the `tools/iotmer.py` registry scaffold pin `iotmertech/iotmer` to `0.3.7`. `iotmer_ble` stays **0.3.4**.

## [0.3.6] - 2026-10-29

### Added

**iotmer**

- **MQTT failover:** one session across an ordered `mqtt_endpoints` list (`primary` / `backup`) from provisioning or `GET /api/v1/devices/auth/mqtt-endpoints` (`Authorization: Bearer` device HTTP token, `If-None-Match` when an ETag is stored). `mqtt_host`, `mqtt_port`, and `mqtt_tls` remain the first endpoint. The device leaves a broker only after Wi-Fi is up, at least `same_host_attempts` failures (floor 3) span `min_fail_window_sec` (floor 300 s), and a successful CONNACK clears that window. `last_good` is written only after CONNACK. While the session is on a backup, the primary is probed with a TLS handshake (no MQTT CONNECT) every `probe_interval_sec` (clamped to 15–60 s); a healthy `failback_healthy_sec` window (floor 300 s) plus jitter returns to the primary. DNS answers are not reused across attempts. A refreshed list does not drop a connected host that is still present. Endpoint `region` is stored only as a label. `policy` keys `backoff_initial_ms`, `backoff_max_ms`, `tcp_timeout_ms`, and `dns_timeout_ms` are ignored; reconnect spacing stays `reconnect_delay_ms`.

### Changed

- Version **0.3.6**. ESP-IDF requirement stays `>=6.0.0,<6.2.0`. Registry pins unchanged: `espressif/cjson` `1.7.19~2`, `espressif/mqtt` `1.0.0`, `espressif/zlib` `1.3.2`.
- Install snippets and the `tools/iotmer.py` registry scaffold pin `iotmertech/iotmer` to `0.3.6`. `iotmer_ble` stays **0.3.4**.

## [0.3.5] - 2026-10-09

### Added

**iotmer**

- `iotmer_wifi_kick()` — non-blocking STA restart. Drops the BSSID lock (all-channel scan, strongest AP; authmode threshold, PMF, and failure retry count unchanged), cancels backoff, then `esp_wifi_disconnect()` / `esp_wifi_stop()` / `esp_wifi_start()`. Returns `ESP_OK` once start is requested, not when an IP exists. `ESP_ERR_WIFI_NOT_STARTED` from disconnect/stop is ignored. Returns `ESP_ERR_INVALID_STATE` when reconnect hold is set (radio untouched) or when no STA credential is available (NVS, else Kconfig).
- `iotmer_wifi_set_autoconnect()` — default remains enabled (`WIFI_EVENT_STA_START` calls `esp_wifi_connect()`; disconnect and backoff keep retrying). When disabled, STA start does not join and disconnect/backoff do not reconnect, so a provisioning scan can call `esp_wifi_start()` while the radio was stopped for BLE without joining the saved AP. Credentials are not cleared.

### Changed

- Version **0.3.5**. ESP-IDF requirement stays `>=6.0.0,<6.2.0`. Registry pins unchanged: `espressif/cjson` `1.7.19~2`, `espressif/mqtt` `1.0.0`, `espressif/zlib` `1.3.2`.
- Install snippets and the `tools/iotmer.py` registry scaffold pin `iotmertech/iotmer` to `0.3.5`. `iotmer_ble` stays **0.3.4**.

## [0.3.4] - 2026-10-07

### Changed

**iotmer**

- Registry dependencies are exact: `espressif/cjson` `1.7.19~2`, `espressif/mqtt` `1.0.0`, `espressif/zlib` `1.3.2`. Installing this release resolves those same component versions on any later day.
- Install snippets pin `iotmertech/iotmer` and `iotmertech/iotmer_ble` to `0.3.4`.
- ESP-IDF requirement is `>=6.0.0,<6.2.0`. CI builds the `v6.0.3` bugfix image.

**iotmer_ble**

- Version **0.3.4**, aligned with `iotmer`. ESP-IDF requirement is `>=6.0.0,<6.2.0`.

## [0.3.3] - 2026-09-09

### Fixed

**iotmer**

- **Multi-AP WiFi (same SSID):** scan all channels and connect to the strongest AP; lock BSSID after IP to avoid roaming disconnects; on failure run a full WiFi stop/start reconnect (fixes stuck link until power cycle).

## [0.3.2] - 2026-09-03

### Changed

**iotmer**

- **HTTPS OTA:** stream GET, erase before TLS, streaming SHA256, Range resume (Cloudflare/ESP32-C3).
- Default `IOTMER_OTA_TIMEOUT_MS` 120 s → 180 s (~1–1.5 MB on C3 often needs 180–300 s).

### Fixed

**iotmer**

- **Cloudflare / ESP32-C3 OTA stall:** `esp_https_ota` erased flash during the TLS GET, filling the lwIP window and resetting the CDN around ~50 KB. Staging erase now runs before the handshake; SHA256 is hashed on the fly (no flash read-back). Dropped connections resume with `Range: bytes=<written>-` (max 8) and the whole attempt retries up to 3 times.

### Notes

- Set `CONFIG_MBEDTLS_SSL_IN_CONTENT_LEN=16384`. Smaller IN buffers fail with `MBEDTLS_ERR_SSL_INVALID_RECORD` (-0x7200) on Cloudflare’s 16 KB TLS records. See `examples/01_provisioning/sdkconfig.defaults` and `docs/sdk/esp-idf/https-ota.md`.

## [0.3.1] - 2026-08-01

### Fixed

**iotmer**

- **Config META use-after-free:** `handle_meta` copied `sha256` from `cJSON` `valuestring` after `cJSON_Delete`, corrupting the hash (heap garbage, `len=64` but non-hex) and causing the device to ignore `config/meta` / skip sync.

## [0.3.0] - 2026-08-01

### Added

**iotmer**

- **Pinned CA trust store:** `iotmer_tls_set_ca_cert_pem()` / `iotmer_config_t.ca_cert_pem` — optional PEM root list for MQTT + HTTPS (provision / OTA / device-auth). Default remains `esp_crt_bundle_attach` (backward compatible). See component README “TLS trust store”.

## [0.2.1] - 2026-07-04

Reliability and memory-safety patch. Both `iotmer` and `iotmer_ble` → **0.2.1**.

### Added

**iotmer**

- `iotmer_config_abort()` — reset a stuck config transfer without reinitializing the whole context
- `IOTMER_CONFIG_TRANSFER_TIMEOUT_MS` (default 30 s) — auto-reset when `config/resp` never completes

### Fixed

**iotmer**

- **TLS hooks:** `on_tls_release` now runs on failed connect, disconnect, and init/start errors — apps that suspend BLE in `on_tls_acquire` are no longer left suspended
- **MQTT disconnect:** `iotmer_disconnect()` publishes retained `{"status":"offline",…}` when LWT is enabled (graceful close no longer leaves stale “online”)
- **Hard reconnect:** no longer blocks the esp_timer task (`vTaskDelay` removed); restart is scheduled via the reconnect timer
- **Firmware poll:** cooperative task stop (no `vTaskDelete` mid-TLS); poll works on a transient creds copy so MQTT paths never read half-cleared credentials
- **Config protocol:** deferred callback buffer race closed (`cb_busy`); chunks placed by `chunk_index` offset; foreign/malformed `config/resp` no longer aborts the active transfer; transfer armed before publish
- **MQTT wildcard:** `a/#` now matches parent topic `a` per MQTT 3.1.1
- **SUBACK:** broker refusal (0x80) reported as negative `rc` in `on_subscribed`
- **NVS:** empty firmware metadata / `dht` / `workspace_slug` keys are erased instead of leaving stale values
- **Provision:** `Content-Length` read as `int64_t` (IDF 5+)
- **Wi‑Fi:** open networks (empty password) use `WIFI_AUTH_OPEN` threshold instead of WPA2-only

**iotmer_ble**

- **Notify:** fixed mbuf leak when `iotmer_ble_send_json()` called while disconnected
- **NimBLE:** GAP terminate / notify / `ble_gatts_chr_updated` no longer called under `ble_hs_lock()` (debug assert)
- **Suspend:** calling `iotmer_ble_suspend()` before init no longer marks the stack suspended with an empty config

### Changed

- `iotmer_reconnect_hard()` returns `ESP_OK` once teardown completes and restart is scheduled (async path when the reconnect timer exists)

## [0.2.0] - 2026-07-03

Breaking release. Legacy API shims removed; all bundled examples updated.

### Added

**iotmer**

- MQTT lifecycle callbacks: `on_connected`, `on_disconnected`, `on_published`, `on_subscribed`, `on_auth_rejected`, `on_phantom_detected`, `user_ctx`
- Phantom connection watchdog (`phantom_timeout_ms`) + `iotmer_ms_since_broker_activity()`
- `iotmer_reconnect_hard()` — full MQTT client restart
- Subscription registry: `iotmer_subscribe()` / `iotmer_unsubscribe()` with wildcard dispatch
- Composable bring-up: `iotmer_wifi_up()`, public `iotmer_ota_apply_if_needed()`, `iotmer_finalize_provisioning()`
- TLS hooks: `on_tls_acquire` / `on_tls_release` + `IOTMER_TLS_MIN_HEAP_GUARD`

**iotmer_ble**

- Lifecycle callbacks: `on_connect`, `on_disconnect`, `on_subscribe`, `on_mtu`
- Configurable `device_name`
- Queued RX dispatch (`rx_queue_len`, `rx_task_stack`)
- `iotmer_ble_suspend()` / `iotmer_ble_resume()` / `iotmer_ble_is_suspended()`

### Fixed

- **Wi‑Fi:** Persistent reconnect with 15–60 s backoff after fast retries. Clears `s_connected` on disconnect. Handles already-started Wi‑Fi without 30 s timeout.
- **MQTT:** Reassembles fragmented inbound messages (`IOTMER_MQTT_RX_ASSEMBLY_MAX`, default 8 KB).
- **OTA:** SHA256 verification before image activation (`ESP_ERR_OTA_VALIDATE_FAILED` on mismatch).
- **Presence:** JSON payload on `{workspace_slug}/{device_key}/presence`. LWT: `{"status":"offline","ts":0}`.
- **Outbox:** Cap via `IOTMER_MQTT_OUTBOX_LIMIT` (default 16 KB).

### Changed

- Removed `commands_cb` / `config_cb` from `iotmer_client_t`. Use `iotmer_subscribe()` or convenience wrappers.
- Presence format: plain `ONLINE`/`OFFLINE` → JSON. Update consumers.
- Component versions: `iotmer` and `iotmer_ble` → **0.2.0**.

### Notes

- BLE encryption: `IOTMER_BLE_REQUIRE_ENC`, `IOTMER_BLE_SMP_IO_CAP` (unchanged).
- BLE multi-frame reassembly: deferred (would break existing mobile wire format).

## [0.1.16] - 2026-06-20

### Fixed

- `iotmer_provision`: send `device_key` in provision POST body when set before the call.

## [0.1.15] - 2026-06-19

### Added

- `iotmer_mqtt_publish()` — all SDK publishes use `esp_mqtt_client_enqueue()`
- Config callbacks deferred to worker task by default (`IOTMER_CONFIG_DEFER_CALLBACKS`)

### Changed

- Presence and subscribe topics: trailing slashes removed

### Fixed

- MQTT thread safety: telemetry, presence, config no longer call `esp_mqtt_client_publish()` from event handler

## [0.1.12] - 2026-04-24

### Added

- `components/iotmer/examples/05_ble_json/` for ESP Component Registry Examples tab

## [0.1.11] - 2026-04-24

### Added

- `device_http_token`, NVS key `dht`, `iotmer_device_auth_bind_claim()`
- Optional `iotmer_ble` component (NimBLE GATT JSON)
- Example `05_ble_json` + Python PC client
- SDK docs: BLE JSON channel and provisioning

### Changed

- Provision logs `device_http_token` presence (never the value)
- Updated `docs/sdk/esp-idf/` scaffold

### Fixed

- BLE advertising payload size on 31-byte limit
