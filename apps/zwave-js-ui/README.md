# Z-Wave JS UI

Upstream image `zwavejs/zwave-js-ui` (no rebuild here). Runs the Z-Wave controller and zwave-js-server (:3000) for Home Assistant.

- `zwave.device`: host `/dev/serial/by-id/...` path; empty = UI only. Mounted at `/dev/zwave`, forced via `ZWAVE_PORT`.
- Network keys from Secret `zwave-js-ui-keys` (`KEY_*` env), created by Ansible from the vault.
- `zwave.seedSettings` is written to `settings.json` on first start only (WS server on, MQTT off).
- No ingress and no auth: NetworkPolicy admits `networkPolicy.allowFrom` only. Admin UI: `kubectl port-forward svc/zwave-js-ui 8091`.
