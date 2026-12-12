# UniFi Network API - v9.0.120 - Referência

> Espelho automático de [`developer.ui.com/network/v9.0.120`](https://developer.ui.com/network/v9.0.120).
> OpenAPI `3.1.0` · 7 operações em 7 paths · atualizado na origem em `2026-12-11T13:21:09.207Z`.

**OpenAPI completo (fonte da verdade):** [`openapi.json`](./openapi.json)

## Índice de endpoints

| Categoria | Método | Path | Operação |
|---|---|---|---|
| Devices | `POST` | `/v1/sites/{siteId}/devices/{deviceId}/actions` | Execute an action on a specific adopted device. |
| Devices | `GET` | `/v1/sites/{siteId}/devices` | List adopted devices of a site (paginated) |
| Devices | `GET` | `/v1/sites/{siteId}/devices/{deviceId}` | Get detailed information about a specific adopted device |
| Devices | `GET` | `/v1/sites/{siteId}/devices/{deviceId}/statistics/latest` | Get latest (live) statistics of a specific adopted device |
| Sites | `GET` | `/v1/sites` | List local sites (paginated) |
| Clients | `GET` | `/v1/sites/{siteId}/clients` | List connected clients of a site (paginated) |
| About application | `GET` | `/v1/info` | Get application info |


---

## Devices


### Execute an action on a specific adopted device.

`POST /v1/sites/{siteId}/devices/{deviceId}/actions`  ·  operationId: `executeDeviceAction`

Execute an action on a specific adopted device. Request body should contain action name and input arguments, if apply.

**Parâmetros**

| Parâmetro | Em | Obrig. | Tipo | Descrição |
|---|---|---|---|---|
| `siteId` | path | sim | string (uuid) |  |
| `deviceId` | path | sim | string (uuid) |  |

**Corpo da requisição** (`application/json`)

- _variantes por `action`: `RESTART`→`Device restart request` (ver openapi.json)_
- `action` **(obrigatório)**: `string`

**Resposta 200** - OK

<details><summary>Exemplo cURL</summary>

```bash
# Local
curl -X POST "https://$UNIFI_HOST/proxy/network/integration/v1/sites/{siteId}/devices/{deviceId}/actions" \
     -H "X-API-KEY: $UNIFI_API_KEY" \
     -H "Content-Type: application/json" -d '{ ... }'
```
```bash
# Remoto (Cloud Connector)
curl -X POST "https://api.ui.com/v1/connector/consoles/$CONSOLE_ID/network/integration/v1/sites/{siteId}/devices/{deviceId}/actions" \
     -H "X-API-Key: $UNIFI_SM_KEY" \
     -H "Content-Type: application/json" -d '{ ... }'
```
</details>


### List adopted devices of a site (paginated)

`GET /v1/sites/{siteId}/devices`  ·  operationId: `getDeviceOverviewPage`

List adopted devices of a site (paginated). Response contains basic information about site's adopted devices.

**Parâmetros**

| Parâmetro | Em | Obrig. | Tipo | Descrição |
|---|---|---|---|---|
| `offset` | query | não |  (int32) | (default 0) |
| `limit` | query | não |  (int32) | (default 25) |
| `siteId` | path | sim | string (uuid) |  |

**Resposta 200** - OK

- `offset`: `integer` (int32) ex: `0`
- `limit`: `integer` (int32) ex: `25`
- `count`: `integer` (int32) ex: `10`
- `totalCount`: `integer` (int32) ex: `1000`
- `data`: `array`
  - _array de_ `obj`:
    - `id`: `string` (uuid)
    - `name`: `string` ex: `IW HD`
    - `model`: `string` ex: `UHDIW`
    - `macAddress`: `string` ex: `94:2a:6f:26:c6:ca`
    - `ipAddress`: `string` ex: `192.168.1.55`
    - `state`: `string` enum: ONLINE, OFFLINE, PENDING_ADOPTION, UPDATING, GETTING_READY, ADOPTING, DELETING, CONNECTION_INTERRUPTED, ISOLATED
    - `features`: `array`
      - _array de_ `string`:
        - `string` enum: switching, accessPoint, gateway
    - `interfaces`: `array`
      - _array de_ `string`:
        - `string` enum: ports, radios

<details><summary>Exemplo cURL</summary>

```bash
# Local
curl -X GET "https://$UNIFI_HOST/proxy/network/integration/v1/sites/{siteId}/devices" \
     -H "X-API-KEY: $UNIFI_API_KEY"
```
```bash
# Remoto (Cloud Connector)
curl -X GET "https://api.ui.com/v1/connector/consoles/$CONSOLE_ID/network/integration/v1/sites/{siteId}/devices" \
     -H "X-API-Key: $UNIFI_SM_KEY"
```
</details>


### Get detailed information about a specific adopted device

`GET /v1/sites/{siteId}/devices/{deviceId}`  ·  operationId: `getDeviceDetails`

Get detailed information about a specific adopted device. Response includes more information about a single device, as well as more detailed information about device features, such as switch ports and/or access point radios

**Parâmetros**

| Parâmetro | Em | Obrig. | Tipo | Descrição |
|---|---|---|---|---|
| `siteId` | path | sim | string (uuid) |  |
| `deviceId` | path | sim | string (uuid) |  |

**Resposta 200** - OK

- `id`: `string` (uuid)
- `name`: `string` ex: `IW HD`
- `model`: `string` ex: `UHDIW`
- `supported`: `boolean`
- `macAddress`: `string` ex: `94:2a:6f:26:c6:ca`
- `ipAddress`: `string` ex: `192.168.1.55`
- `state`: `string` enum: ONLINE, OFFLINE, PENDING_ADOPTION, UPDATING, GETTING_READY, ADOPTING, DELETING, CONNECTION_INTERRUPTED, ISOLATED
- `firmwareVersion`: `string` ex: `6.6.55`
- `firmwareUpdatable`: `boolean`
- `adoptedAt`: `string` (date-time)
- `provisionedAt`: `string` (date-time)
- `configurationId`: `string` ex: `7596498d2f367dc2`
- `uplink`: Uplink interface is device's connection to the parent device in the network topology
  - `deviceId`: `string` (uuid)
- `features`
  - `switching`
  - `accessPoint`
- `interfaces`
  - `ports`: `array`
    - _array de_ `obj`:
      - `idx`: `integer` (int32) ex: `1`
      - `state`: `string` enum: UP, DOWN, UNKNOWN
      - `connector`: `string` enum: RJ45, SFP, SFPPLUS, SFP28, QSFP28
      - `maxSpeedMbps`: `integer` (int32) ex: `10000`
      - `speedMbps`: `integer` (int32) ex: `1000`
  - `radios`: `array`
    - _array de_ `obj`:
      - `wlanStandard`: `string` enum: 802.11a, 802.11b, 802.11g, 802.11n, 802.11ac, 802.11ax, 802.11be
      - `frequencyGHz`: `string` enum: 2.4, 5, 6, 60
      - `channelWidthMHz`: `integer` (int32) ex: `40`
      - `channel`: `integer` (int32) ex: `36`

<details><summary>Exemplo cURL</summary>

```bash
# Local
curl -X GET "https://$UNIFI_HOST/proxy/network/integration/v1/sites/{siteId}/devices/{deviceId}" \
     -H "X-API-KEY: $UNIFI_API_KEY"
```
```bash
# Remoto (Cloud Connector)
curl -X GET "https://api.ui.com/v1/connector/consoles/$CONSOLE_ID/network/integration/v1/sites/{siteId}/devices/{deviceId}" \
     -H "X-API-Key: $UNIFI_SM_KEY"
```
</details>


### Get latest (live) statistics of a specific adopted device

`GET /v1/sites/{siteId}/devices/{deviceId}/statistics/latest`  ·  operationId: `getDeviceLatestStatistics`

Get latest (live) statistics of a specific adopted device. Response contains latest readings from a single device, such as CPU and memory utilization, uptime, uplink tx/rx rates etc

**Parâmetros**

| Parâmetro | Em | Obrig. | Tipo | Descrição |
|---|---|---|---|---|
| `siteId` | path | sim | string (uuid) |  |
| `deviceId` | path | sim | string (uuid) |  |

**Resposta 200** - OK

- `uptimeSec`: `integer` (int64)
- `lastHeartbeatAt`: `string` (date-time)
- `nextHeartbeatAt`: `string` (date-time)
- `loadAverage1Min`: `number` (double)
- `loadAverage5Min`: `number` (double)
- `loadAverage15Min`: `number` (double)
- `cpuUtilizationPct`: `number` (double)
- `memoryUtilizationPct`: `number` (double)
- `uplink`
  - `txRateBps`: `integer` (int64)
  - `rxRateBps`: `integer` (int64)
- `interfaces`
  - `radios`: `array`
    - _array de_ `obj`:
      - `frequencyGHz`: `string` enum: 2.4, 5, 6, 60
      - `txRetriesPct`: `number` (double)

<details><summary>Exemplo cURL</summary>

```bash
# Local
curl -X GET "https://$UNIFI_HOST/proxy/network/integration/v1/sites/{siteId}/devices/{deviceId}/statistics/latest" \
     -H "X-API-KEY: $UNIFI_API_KEY"
```
```bash
# Remoto (Cloud Connector)
curl -X GET "https://api.ui.com/v1/connector/consoles/$CONSOLE_ID/network/integration/v1/sites/{siteId}/devices/{deviceId}/statistics/latest" \
     -H "X-API-Key: $UNIFI_SM_KEY"
```
</details>


---

## Sites


### List local sites (paginated)

`GET /v1/sites`  ·  operationId: `getSiteOverviewPage`

List local sites managed by this Network application (paginated). Setups using Multi-Site option enabled will return all created sites, while if option is disabled it will return just the default site.

**Parâmetros**

| Parâmetro | Em | Obrig. | Tipo | Descrição |
|---|---|---|---|---|
| `offset` | query | não |  (int32) | (default 0) |
| `limit` | query | não |  (int32) | (default 25) |

**Resposta 200** - OK

- `offset`: `integer` (int32) ex: `0`
- `limit`: `integer` (int32) ex: `25`
- `count`: `integer` (int32) ex: `10`
- `totalCount`: `integer` (int32) ex: `1000`
- `data`: `array`
  - _array de_ `obj`:
    - `id`: `string` (uuid)
    - `name`: `string`

<details><summary>Exemplo cURL</summary>

```bash
# Local
curl -X GET "https://$UNIFI_HOST/proxy/network/integration/v1/sites" \
     -H "X-API-KEY: $UNIFI_API_KEY"
```
```bash
# Remoto (Cloud Connector)
curl -X GET "https://api.ui.com/v1/connector/consoles/$CONSOLE_ID/network/integration/v1/sites" \
     -H "X-API-Key: $UNIFI_SM_KEY"
```
</details>


---

## Clients


### List connected clients of a site (paginated)

`GET /v1/sites/{siteId}/clients`  ·  operationId: `getConnectedClientOverviewPage`

List connected clients of a site (paginated). Clients are either physical devices (computers, smartphones, connected by wire or wirelessly), or active VPN connections.

**Parâmetros**

| Parâmetro | Em | Obrig. | Tipo | Descrição |
|---|---|---|---|---|
| `offset` | query | não |  (int32) | (default 0) |
| `limit` | query | não |  (int32) | (default 25) |
| `siteId` | path | sim | string (uuid) |  |

**Resposta 200** - OK

- `offset`: `integer` (int32) ex: `0`
- `limit`: `integer` (int32) ex: `25`
- `count`: `integer` (int32) ex: `10`
- `totalCount`: `integer` (int32) ex: `1000`
- `data`: `array`
  - _array de_ `obj`:
    - _variantes por `type`: `WIRED`→`Wired client overview`, `WIRELESS`→`Wireless client overview`, `VPN`→`VPN client (connection) overview`, `TELEPORT`→`Teleport client (connection) overview` (ver openapi.json)_
    - `id`: `string` (uuid)
    - `name`: `string`
    - `connectedAt`: `string` (date-time)
    - `ipAddress`: `string`
    - `type` **(obrigatório)**: `string`

<details><summary>Exemplo cURL</summary>

```bash
# Local
curl -X GET "https://$UNIFI_HOST/proxy/network/integration/v1/sites/{siteId}/clients" \
     -H "X-API-KEY: $UNIFI_API_KEY"
```
```bash
# Remoto (Cloud Connector)
curl -X GET "https://api.ui.com/v1/connector/consoles/$CONSOLE_ID/network/integration/v1/sites/{siteId}/clients" \
     -H "X-API-Key: $UNIFI_SM_KEY"
```
</details>


---

## About application


### Get application info

`GET /v1/info`  ·  operationId: `getInfo`

Get generic information about the Network application

**Resposta 200** - OK

- `applicationVersion`: `string` ex: `9.1.0`

<details><summary>Exemplo cURL</summary>

```bash
# Local
curl -X GET "https://$UNIFI_HOST/proxy/network/integration/v1/info" \
     -H "X-API-KEY: $UNIFI_API_KEY"
```
```bash
# Remoto (Cloud Connector)
curl -X GET "https://api.ui.com/v1/connector/consoles/$CONSOLE_ID/network/integration/v1/info" \
     -H "X-API-Key: $UNIFI_SM_KEY"
```
</details>
