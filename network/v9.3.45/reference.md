# UniFi Network API - v9.3.45 - Referência

> Espelho automático de [`developer.ui.com/network/v9.3.45`](https://developer.ui.com/network/v9.3.45).
> OpenAPI `3.1.0` · 15 operações em 12 paths · atualizado na origem em `2026-12-10T02:16:25.769Z`.

**OpenAPI completo (fonte da verdade):** [`openapi.json`](./openapi.json)

## Errors

All endpoints use the same generic error message format:

## Índice de endpoints

| Categoria | Método | Path | Operação |
|---|---|---|---|
| About Application | `GET` | `/v1/info` | Get Application Info |
| Sites | `GET` | `/v1/sites` | List Local Sites |
| UniFi Devices | `GET` | `/v1/sites/{siteId}/devices` | List Devices |
| UniFi Devices | `GET` | `/v1/sites/{siteId}/devices/{deviceId}` | Get Device Details |
| UniFi Devices | `POST` | `/v1/sites/{siteId}/devices/{deviceId}/actions` | Execute Device Action |
| UniFi Devices | `POST` | `/v1/sites/{siteId}/devices/{deviceId}/interfaces/ports/{portIdx}/actions` | Execute Port Action |
| UniFi Devices | `GET` | `/v1/sites/{siteId}/devices/{deviceId}/statistics/latest` | Get Latest Device Statistics |
| Clients | `GET` | `/v1/sites/{siteId}/clients` | List Connected Clients |
| Clients | `GET` | `/v1/sites/{siteId}/clients/{clientId}` | Get Connected Client Details |
| Clients | `POST` | `/v1/sites/{siteId}/clients/{clientId}/actions` | Execute Client Action |
| Hotspot Vouchers | `GET` | `/v1/sites/{siteId}/hotspot/vouchers` | List Vouchers |
| Hotspot Vouchers | `POST` | `/v1/sites/{siteId}/hotspot/vouchers` | Generate Vouchers |
| Hotspot Vouchers | `DELETE` | `/v1/sites/{siteId}/hotspot/vouchers` | Delete Vouchers |
| Hotspot Vouchers | `GET` | `/v1/sites/{siteId}/hotspot/vouchers/{voucherId}` | Get Voucher Details |
| Hotspot Vouchers | `DELETE` | `/v1/sites/{siteId}/hotspot/vouchers/{voucherId}` | Delete Voucher |


---

## About Application


### Get Application Info

`GET /v1/info`  ·  operationId: `getInfo`

Retrieve general information about the UniFi Network application.

**Resposta 200** - OK

- `applicationVersion` **(obrigatório)**: `string` ex: `9.1.0`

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


---

## Sites


### List Local Sites

`GET /v1/sites`  ·  operationId: `getSiteOverviewPage`

Retrieve a paginated list of local sites managed by this Network application.
Site ID is required for other UniFi Network API calls.

<details>
<summary>Filterable properties (click to expand)</summary>

|Name|Type|Allowed functions|
|-|-|-|
|`id`|`UUID`|`eq` `ne` `in` `notIn`|
|`internalReference`|`STRING`|`eq` `ne` `in` `notIn`|
|`name`|`STRING`|`eq` `ne` `in` `notIn`|
</details>

**Parâmetros**

| Parâmetro | Em | Obrig. | Tipo | Descrição |
|---|---|---|---|---|
| `offset` | query | não |  (int32) | (default 0) |
| `limit` | query | não |  (int32) | (default 25) |
| `filter` | query | não | string |  |

**Resposta 200** - OK

- `count` **(obrigatório)**: `integer` (int32) ex: `10`
- `data` **(obrigatório)**: `array`
  - _array de_ `obj`:
    - `id` **(obrigatório)**: `string` (uuid)
    - `internalReference` **(obrigatório)**: `string` - Internal unique name of the site used in older APIs
    - `name` **(obrigatório)**: `string`
- `limit` **(obrigatório)**: `integer` (int32) ex: `25`
- `offset` **(obrigatório)**: `integer` (int64) ex: `0`
- `totalCount` **(obrigatório)**: `integer` (int64) ex: `1000`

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

## UniFi Devices


### List Devices

`GET /v1/sites/{siteId}/devices`  ·  operationId: `getDeviceOverviewPage`

Retrieve a paginated list of all adopted devices on a site, including basic device information.

**Parâmetros**

| Parâmetro | Em | Obrig. | Tipo | Descrição |
|---|---|---|---|---|
| `offset` | query | não |  (int32) | (default 0) |
| `limit` | query | não |  (int32) | (default 25) |
| `siteId` | path | sim | string (uuid) |  |

**Resposta 200** - OK

- `count` **(obrigatório)**: `integer` (int32) ex: `10`
- `data` **(obrigatório)**: `array`
  - _array de_ `obj`:
    - `features` **(obrigatório)**: `array`
      - _array de_ `string`:
        - `string` enum: switching, accessPoint, gateway
    - `id` **(obrigatório)**: `string` (uuid)
    - `interfaces` **(obrigatório)**: `array`
      - _array de_ `string`:
        - `string` enum: ports, radios
    - `ipAddress` **(obrigatório)**: `string` ex: `192.168.1.55`
    - `macAddress` **(obrigatório)**: `string` ex: `94:2a:6f:26:c6:ca`
    - `model` **(obrigatório)**: `string` ex: `UHDIW`
    - `name` **(obrigatório)**: `string` ex: `IW HD`
    - `state` **(obrigatório)**: `string` enum: ONLINE, OFFLINE, PENDING_ADOPTION, UPDATING, GETTING_READY, ADOPTING, DELETING, CONNECTION_INTERRUPTED, ISOLATED
- `limit` **(obrigatório)**: `integer` (int32) ex: `25`
- `offset` **(obrigatório)**: `integer` (int64) ex: `0`
- `totalCount` **(obrigatório)**: `integer` (int64) ex: `1000`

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


### Get Device Details

`GET /v1/sites/{siteId}/devices/{deviceId}`  ·  operationId: `getDeviceDetails`

Retrieve detailed information about a specific adopted device, including firmware versioning, uplink state, details about device features and interfaces (ports, radios) and other key attributes.

**Parâmetros**

| Parâmetro | Em | Obrig. | Tipo | Descrição |
|---|---|---|---|---|
| `siteId` | path | sim | string (uuid) |  |
| `deviceId` | path | sim | string (uuid) |  |

**Resposta 200** - OK

- `adoptedAt`: `string` (date-time)
- `configurationId` **(obrigatório)**: `string` ex: `7596498d2f367dc2`
- `features` **(obrigatório)**
  - `accessPoint`
  - `switching`
- `firmwareUpdatable` **(obrigatório)**: `boolean`
- `firmwareVersion`: `string` ex: `6.6.55`
- `id` **(obrigatório)**: `string` (uuid)
- `interfaces` **(obrigatório)**
  - `ports`: `array`
    - _array de_ `obj`:
      - `connector` **(obrigatório)**: `string` enum: RJ45, SFP, SFPPLUS, SFP28, QSFP28
      - `idx` **(obrigatório)**: `integer` (int32) ex: `1`
      - `maxSpeedMbps` **(obrigatório)**: `integer` (int32) ex: `10000`
      - `poe`
        - `enabled` **(obrigatório)**: `boolean` - Whether the PoE feature is enabled on the port
        - `standard` **(obrigatório)**: `string` enum: 802.3af, 802.3at, 802.3bt ex: `802.3bt`
        - `state` **(obrigatório)**: `string` enum: UP, DOWN, LIMITED, UNKNOWN - Whether the port currently supplies power to the (connected) device.
        - `type` **(obrigatório)**: `integer` (int32) enum: 1, 2, 3, 4 ex: `3`
      - `speedMbps`: `integer` (int32) ex: `1000`
      - `state` **(obrigatório)**: `string` enum: UP, DOWN, UNKNOWN
  - `radios`: `array`
    - _array de_ `obj`:
      - `channel`: `integer` (int32) ex: `36`
      - `channelWidthMHz` **(obrigatório)**: `integer` (int32) ex: `40`
      - `frequencyGHz` **(obrigatório)**: `string` enum: 2.4, 5, 6, 60
      - `wlanStandard` **(obrigatório)**: `string` enum: 802.11a, 802.11b, 802.11g, 802.11n, 802.11ac, 802.11ax, 802.11be
- `ipAddress` **(obrigatório)**: `string` ex: `192.168.1.55`
- `macAddress` **(obrigatório)**: `string` ex: `94:2a:6f:26:c6:ca`
- `model` **(obrigatório)**: `string` ex: `UHDIW`
- `name` **(obrigatório)**: `string` ex: `IW HD`
- `provisionedAt`: `string` (date-time)
- `state` **(obrigatório)**: `string` enum: ONLINE, OFFLINE, PENDING_ADOPTION, UPDATING, GETTING_READY, ADOPTING, DELETING, CONNECTION_INTERRUPTED, ISOLATED
- `supported` **(obrigatório)**: `boolean`
- `uplink`: Uplink interface is device's connection to the parent device in the network topology
  - `deviceId` **(obrigatório)**: `string` (uuid)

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


### Execute Device Action

`POST /v1/sites/{siteId}/devices/{deviceId}/actions`  ·  operationId: `executeDeviceAction`

Perform an action on an specific adopted device. The request body must include the action name and any applicable input arguments.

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


### Execute Port Action

`POST /v1/sites/{siteId}/devices/{deviceId}/interfaces/ports/{portIdx}/actions`  ·  operationId: `executePortAction`

Perform an action on a specific device port. The request body must include the action name and any applicable input arguments.

**Parâmetros**

| Parâmetro | Em | Obrig. | Tipo | Descrição |
|---|---|---|---|---|
| `portIdx` | path | sim | integer (int32) |  |
| `siteId` | path | sim | string (uuid) |  |
| `deviceId` | path | sim | string (uuid) |  |

**Corpo da requisição** (`application/json`)

- _variantes por `action`: `POWER_CYCLE`→`Port PoE power-cycle request` (ver openapi.json)_
- `action` **(obrigatório)**: `string`

**Resposta 200** - OK

<details><summary>Exemplo cURL</summary>

```bash
# Local
curl -X POST "https://$UNIFI_HOST/proxy/network/integration/v1/sites/{siteId}/devices/{deviceId}/interfaces/ports/{portIdx}/actions" \
     -H "X-API-KEY: $UNIFI_API_KEY" \
     -H "Content-Type: application/json" -d '{ ... }'
```
```bash
# Remoto (Cloud Connector)
curl -X POST "https://api.ui.com/v1/connector/consoles/$CONSOLE_ID/network/integration/v1/sites/{siteId}/devices/{deviceId}/interfaces/ports/{portIdx}/actions" \
     -H "X-API-Key: $UNIFI_SM_KEY" \
     -H "Content-Type: application/json" -d '{ ... }'
```
</details>


### Get Latest Device Statistics

`GET /v1/sites/{siteId}/devices/{deviceId}/statistics/latest`  ·  operationId: `getDeviceLatestStatistics`

Retrieve the latest real-time statistics of a specific adopted device, such as uptime, data transmission rates, CPU and memory utilization.

**Parâmetros**

| Parâmetro | Em | Obrig. | Tipo | Descrição |
|---|---|---|---|---|
| `siteId` | path | sim | string (uuid) |  |
| `deviceId` | path | sim | string (uuid) |  |

**Resposta 200** - OK

- `cpuUtilizationPct`: `number` (double)
- `interfaces` **(obrigatório)**
  - `radios`: `array`
    - _array de_ `obj`:
      - `frequencyGHz` **(obrigatório)**: `string` enum: 2.4, 5, 6, 60
      - `txRetriesPct`: `number` (double)
- `lastHeartbeatAt`: `string` (date-time)
- `loadAverage15Min`: `number` (double)
- `loadAverage1Min`: `number` (double)
- `loadAverage5Min`: `number` (double)
- `memoryUtilizationPct`: `number` (double)
- `nextHeartbeatAt`: `string` (date-time)
- `uplink`
  - `rxRateBps`: `integer` (int64)
  - `txRateBps`: `integer` (int64)
- `uptimeSec`: `integer` (int64)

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

## Clients


### List Connected Clients

`GET /v1/sites/{siteId}/clients`  ·  operationId: `getConnectedClientOverviewPage`

Retrieve a paginated list of all connected clients on a site, including physical devices (computers, smartphones) and active VPN connections.

<details>
<summary>Filterable properties (click to expand)</summary>

|Name|Type|Allowed functions|
|-|-|-|
|`id`|`UUID`|`eq` `ne` `in` `notIn`|
|`type`|`STRING`|`eq` `ne` `in` `notIn`|
|`macAddress`|`STRING`|`isNull` `isNotNull` `eq` `ne` `in` `notIn`|
|`ipAddress`|`STRING`|`isNull` `isNotNull` `eq` `ne` `in` `notIn`|
|`connectedAt`|`TIMESTAMP`|`isNull` `isNotNull` `eq` `ne` `gt` `ge` `lt` `le`|
|`access.type`|`STRING`|`eq` `ne` `in` `notIn`|
|`access.authorized`|`BOOLEAN`|`isNull` `isNotNull` `eq` `ne`|
</details>

**Parâmetros**

| Parâmetro | Em | Obrig. | Tipo | Descrição |
|---|---|---|---|---|
| `offset` | query | não |  (int32) | (default 0) |
| `limit` | query | não |  (int32) | (default 25) |
| `filter` | query | não | string |  |
| `siteId` | path | sim | string (uuid) |  |

**Resposta 200** - OK

- `count` **(obrigatório)**: `integer` (int32) ex: `10`
- `data` **(obrigatório)**: `array`
  - _array de_ `obj`:
    - _variantes por `type`: `TELEPORT`→`Teleport client (connection) overview`, `VPN`→`VPN client (connection) overview`, `WIRED`→`Wired client overview`, `WIRELESS`→`Wireless client overview` (ver openapi.json)_
    - `access` **(obrigatório)**
    - `connectedAt`: `string` (date-time)
    - `id` **(obrigatório)**: `string` (uuid)
    - `ipAddress`: `string`
    - `name` **(obrigatório)**: `string`
    - `type` **(obrigatório)**: `string`
- `limit` **(obrigatório)**: `integer` (int32) ex: `25`
- `offset` **(obrigatório)**: `integer` (int64) ex: `0`
- `totalCount` **(obrigatório)**: `integer` (int64) ex: `1000`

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


### Get Connected Client Details

`GET /v1/sites/{siteId}/clients/{clientId}`  ·  operationId: `getConnectedClientDetails`

Retrieve detailed information about a specific connected client, including name, IP address, MAC address, connection type and access information.

**Parâmetros**

| Parâmetro | Em | Obrig. | Tipo | Descrição |
|---|---|---|---|---|
| `clientId` | path | sim | string (uuid) |  |
| `siteId` | path | sim | string (uuid) |  |

**Resposta 200** - OK

- _variantes por `type`: `TELEPORT`→`Teleport client (connection) details`, `VPN`→`VPN client (connection) details`, `WIRED`→`Wired client details`, `WIRELESS`→`Wireless client details` (ver openapi.json)_
- `access` **(obrigatório)**
- `connectedAt`: `string` (date-time)
- `id` **(obrigatório)**: `string` (uuid)
- `ipAddress`: `string`
- `name` **(obrigatório)**: `string`
- `type` **(obrigatório)**: `string`

<details><summary>Exemplo cURL</summary>

```bash
# Local
curl -X GET "https://$UNIFI_HOST/proxy/network/integration/v1/sites/{siteId}/clients/{clientId}" \
     -H "X-API-KEY: $UNIFI_API_KEY"
```
```bash
# Remoto (Cloud Connector)
curl -X GET "https://api.ui.com/v1/connector/consoles/$CONSOLE_ID/network/integration/v1/sites/{siteId}/clients/{clientId}" \
     -H "X-API-Key: $UNIFI_SM_KEY"
```
</details>


### Execute Client Action

`POST /v1/sites/{siteId}/clients/{clientId}/actions`  ·  operationId: `executeConnectedClientAction`

Perform an action on a specific connected client. The request body must include the action name and any applicable input arguments.

**Parâmetros**

| Parâmetro | Em | Obrig. | Tipo | Descrição |
|---|---|---|---|---|
| `clientId` | path | sim | string (uuid) |  |
| `siteId` | path | sim | string (uuid) |  |

**Corpo da requisição** (`application/json`)

- _variantes por `action`: `AUTHORIZE_GUEST_ACCESS`→`Guest access authorization request`, `UNAUTHORIZE_GUEST_ACCESS`→`Guest access unauthorization request` (ver openapi.json)_
- `action` **(obrigatório)**: `string`

**Resposta 200** - OK

- _variantes por `action`: `AUTHORIZE_GUEST_ACCESS`→`Guest access authorization response`, `UNAUTHORIZE_GUEST_ACCESS`→`Guest access unauthorization response` (ver openapi.json)_
- `action` **(obrigatório)**: `string`

<details><summary>Exemplo cURL</summary>

```bash
# Local
curl -X POST "https://$UNIFI_HOST/proxy/network/integration/v1/sites/{siteId}/clients/{clientId}/actions" \
     -H "X-API-KEY: $UNIFI_API_KEY" \
     -H "Content-Type: application/json" -d '{ ... }'
```
```bash
# Remoto (Cloud Connector)
curl -X POST "https://api.ui.com/v1/connector/consoles/$CONSOLE_ID/network/integration/v1/sites/{siteId}/clients/{clientId}/actions" \
     -H "X-API-Key: $UNIFI_SM_KEY" \
     -H "Content-Type: application/json" -d '{ ... }'
```
</details>


---

## Hotspot Vouchers


### List Vouchers

`GET /v1/sites/{siteId}/hotspot/vouchers`  ·  operationId: `getVouchers`

Retrieve a paginated list of Hotspot vouchers.

<details>
<summary>Filterable properties (click to expand)</summary>

|Name|Type|Allowed functions|
|-|-|-|
|`id`|`UUID`|`eq` `ne` `in` `notIn`|
|`createdAt`|`TIMESTAMP`|`eq` `ne` `gt` `ge` `lt` `le`|
|`name`|`STRING`|`eq` `ne` `in` `notIn` `like`|
|`code`|`STRING`|`eq` `ne` `in` `notIn`|
|`authorizedGuestLimit`|`NUMBER`|`isNull` `isNotNull` `eq` `ne` `gt` `ge` `lt` `le`|
|`authorizedGuestCount`|`NUMBER`|`eq` `ne` `gt` `ge` `lt` `le`|
|`activatedAt`|`TIMESTAMP`|`eq` `ne` `gt` `ge` `lt` `le`|
|`expiresAt`|`TIMESTAMP`|`eq` `ne` `gt` `ge` `lt` `le`|
|`expired`|`BOOLEAN`|`eq` `ne`|
|`timeLimitMinutes`|`NUMBER`|`eq` `ne` `gt` `ge` `lt` `le`|
|`dataUsageLimitMBytes`|`NUMBER`|`isNull` `isNotNull` `eq` `ne` `gt` `ge` `lt` `le`|
|`rxRateLimitKbps`|`NUMBER`|`isNull` `isNotNull` `eq` `ne` `gt` `ge` `lt` `le`|
|`txRateLimitKbps`|`NUMBER`|`isNull` `isNotNull` `eq` `ne` `gt` `ge` `lt` `le`|
</details>

**Parâmetros**

| Parâmetro | Em | Obrig. | Tipo | Descrição |
|---|---|---|---|---|
| `offset` | query | não |  (int32) | (default 0) |
| `limit` | query | não |  (int32) | (default 100) |
| `filter` | query | não | string |  |
| `siteId` | path | sim | string (uuid) |  |

**Resposta 200** - OK

- `count` **(obrigatório)**: `integer` (int32) ex: `10`
- `data` **(obrigatório)**: `array`
  - _array de_ `obj`:
    - `activatedAt`: `string` (date-time) - (Optional) timestamp when the voucher has been activated (authorization time of the first guest)
    - `authorizedGuestCount` **(obrigatório)**: `integer` (int64) ex: `0` - For how many guests the voucher has been used to authorize network access
    - `authorizedGuestLimit`: `integer` (int64) ex: `1` - (Optional) limit for how many different guests can use the same voucher to authorize network access
    - `code` **(obrigatório)**: `string` ex: `4861409510` - Secret code to active the voucher using the Hotspot portal
    - `createdAt` **(obrigatório)**: `string` (date-time)
    - `dataUsageLimitMBytes`: `integer` (int64) ex: `1024` - (Optional) data usage limit in megabytes
    - `expired` **(obrigatório)**: `boolean` - Whether the voucher has been expired and can no longer be used to authorize network access
    - `expiresAt`: `string` (date-time) - (Optional) timestamp when the voucher will become expired. All guests using the voucher will be unauthorized from network access
    - `id` **(obrigatório)**: `string` (uuid)
    - `name` **(obrigatório)**: `string` ex: `hotel-guest` - Voucher note, may contain duplicate values across multiple vouchers
    - `rxRateLimitKbps`: `integer` (int64) ex: `1000` - (Optional) download rate limit in kilobits per second
    - `timeLimitMinutes` **(obrigatório)**: `integer` (int64) ex: `1440` - How long (in minutes) the voucher will provide access to the network since authorization of the first guest. Subsequently connected guests, if allowed, will …
    - `txRateLimitKbps`: `integer` (int64) ex: `1000` - (Optional) upload rate limit in kilobits per second
- `limit` **(obrigatório)**: `integer` (int32) ex: `25`
- `offset` **(obrigatório)**: `integer` (int64) ex: `0`
- `totalCount` **(obrigatório)**: `integer` (int64) ex: `1000`

<details><summary>Exemplo cURL</summary>

```bash
# Local
curl -X GET "https://$UNIFI_HOST/proxy/network/integration/v1/sites/{siteId}/hotspot/vouchers" \
     -H "X-API-KEY: $UNIFI_API_KEY"
```
```bash
# Remoto (Cloud Connector)
curl -X GET "https://api.ui.com/v1/connector/consoles/$CONSOLE_ID/network/integration/v1/sites/{siteId}/hotspot/vouchers" \
     -H "X-API-Key: $UNIFI_SM_KEY"
```
</details>


### Generate Vouchers

`POST /v1/sites/{siteId}/hotspot/vouchers`  ·  operationId: `createVouchers`

Create one or more Hotspot vouchers.

**Parâmetros**

| Parâmetro | Em | Obrig. | Tipo | Descrição |
|---|---|---|---|---|
| `siteId` | path | sim | string (uuid) |  |

**Corpo da requisição** (`application/json`)

- `authorizedGuestLimit`: `integer` (int64) ex: `1` - (Optional) limit for how many different guests can use the same voucher to authorize network access
- `count`: `integer` (int32) default=1 - Number of vouchers to generate
- `dataUsageLimitMBytes`: `integer` (int64) - (Optional) data usage limit in megabytes
- `name` **(obrigatório)**: `string` - Voucher note, duplicated across all generated vouchers
- `rxRateLimitKbps`: `integer` (int64) - (Optional) download rate limit in kilobits per second
- `timeLimitMinutes` **(obrigatório)**: `integer` (int64) - How long (in minutes) the voucher will provide access to the network since authorization of the first guest. Subsequently connected guests, if allowed, will …
- `txRateLimitKbps`: `integer` (int64) - (Optional) upload rate limit in kilobits per second

**Resposta 201** - Created

- `vouchers`: `array`
  - _array de_ `obj`:
    - `activatedAt`: `string` (date-time) - (Optional) timestamp when the voucher has been activated (authorization time of the first guest)
    - `authorizedGuestCount` **(obrigatório)**: `integer` (int64) ex: `0` - For how many guests the voucher has been used to authorize network access
    - `authorizedGuestLimit`: `integer` (int64) ex: `1` - (Optional) limit for how many different guests can use the same voucher to authorize network access
    - `code` **(obrigatório)**: `string` ex: `4861409510` - Secret code to active the voucher using the Hotspot portal
    - `createdAt` **(obrigatório)**: `string` (date-time)
    - `dataUsageLimitMBytes`: `integer` (int64) ex: `1024` - (Optional) data usage limit in megabytes
    - `expired` **(obrigatório)**: `boolean` - Whether the voucher has been expired and can no longer be used to authorize network access
    - `expiresAt`: `string` (date-time) - (Optional) timestamp when the voucher will become expired. All guests using the voucher will be unauthorized from network access
    - `id` **(obrigatório)**: `string` (uuid)
    - `name` **(obrigatório)**: `string` ex: `hotel-guest` - Voucher note, may contain duplicate values across multiple vouchers
    - `rxRateLimitKbps`: `integer` (int64) ex: `1000` - (Optional) download rate limit in kilobits per second
    - `timeLimitMinutes` **(obrigatório)**: `integer` (int64) ex: `1440` - How long (in minutes) the voucher will provide access to the network since authorization of the first guest. Subsequently connected guests, if allowed, will …
    - `txRateLimitKbps`: `integer` (int64) ex: `1000` - (Optional) upload rate limit in kilobits per second

<details><summary>Exemplo cURL</summary>

```bash
# Local
curl -X POST "https://$UNIFI_HOST/proxy/network/integration/v1/sites/{siteId}/hotspot/vouchers" \
     -H "X-API-KEY: $UNIFI_API_KEY" \
     -H "Content-Type: application/json" -d '{ ... }'
```
```bash
# Remoto (Cloud Connector)
curl -X POST "https://api.ui.com/v1/connector/consoles/$CONSOLE_ID/network/integration/v1/sites/{siteId}/hotspot/vouchers" \
     -H "X-API-Key: $UNIFI_SM_KEY" \
     -H "Content-Type: application/json" -d '{ ... }'
```
</details>


### Delete Vouchers

`DELETE /v1/sites/{siteId}/hotspot/vouchers`  ·  operationId: `deleteVouchers`

Remove Hotspot vouchers based on the specified filter criteria.

<details>
<summary>Filterable properties (click to expand)</summary>

|Name|Type|Allowed functions|
|-|-|-|
|`id`|`UUID`|`eq` `ne` `in` `notIn`|
|`createdAt`|`TIMESTAMP`|`eq` `ne` `gt` `ge` `lt` `le`|
|`name`|`STRING`|`eq` `ne` `in` `notIn` `like`|
|`code`|`STRING`|`eq` `ne` `in` `notIn`|
|`authorizedGuestLimit`|`NUMBER`|`isNull` `isNotNull` `eq` `ne` `gt` `ge` `lt` `le`|
|`authorizedGuestCount`|`NUMBER`|`eq` `ne` `gt` `ge` `lt` `le`|
|`activatedAt`|`TIMESTAMP`|`eq` `ne` `gt` `ge` `lt` `le`|
|`expiresAt`|`TIMESTAMP`|`eq` `ne` `gt` `ge` `lt` `le`|
|`expired`|`BOOLEAN`|`eq` `ne`|
|`timeLimitMinutes`|`NUMBER`|`eq` `ne` `gt` `ge` `lt` `le`|
|`dataUsageLimitMBytes`|`NUMBER`|`isNull` `isNotNull` `eq` `ne` `gt` `ge` `lt` `le`|
|`rxRateLimitKbps`|`NUMBER`|`isNull` `isNotNull` `eq` `ne` `gt` `ge` `lt` `le`|
|`txRateLimitKbps`|`NUMBER`|`isNull` `isNotNull` `eq` `ne` `gt` `ge` `lt` `le`|
</details>

**Parâmetros**

| Parâmetro | Em | Obrig. | Tipo | Descrição |
|---|---|---|---|---|
| `filter` | query | sim | string |  |
| `siteId` | path | sim | string (uuid) |  |

**Resposta 200** - OK

- `vouchersDeleted`: `integer` (int64)

<details><summary>Exemplo cURL</summary>

```bash
# Local
curl -X DELETE "https://$UNIFI_HOST/proxy/network/integration/v1/sites/{siteId}/hotspot/vouchers" \
     -H "X-API-KEY: $UNIFI_API_KEY"
```
```bash
# Remoto (Cloud Connector)
curl -X DELETE "https://api.ui.com/v1/connector/consoles/$CONSOLE_ID/network/integration/v1/sites/{siteId}/hotspot/vouchers" \
     -H "X-API-Key: $UNIFI_SM_KEY"
```
</details>


### Get Voucher Details

`GET /v1/sites/{siteId}/hotspot/vouchers/{voucherId}`  ·  operationId: `getVoucher`

Retrieve details of a specific Hotspot voucher.

**Parâmetros**

| Parâmetro | Em | Obrig. | Tipo | Descrição |
|---|---|---|---|---|
| `voucherId` | path | sim | string (uuid) |  |
| `siteId` | path | sim | string (uuid) |  |

**Resposta 200** - OK

- `activatedAt`: `string` (date-time) - (Optional) timestamp when the voucher has been activated (authorization time of the first guest)
- `authorizedGuestCount` **(obrigatório)**: `integer` (int64) ex: `0` - For how many guests the voucher has been used to authorize network access
- `authorizedGuestLimit`: `integer` (int64) ex: `1` - (Optional) limit for how many different guests can use the same voucher to authorize network access
- `code` **(obrigatório)**: `string` ex: `4861409510` - Secret code to active the voucher using the Hotspot portal
- `createdAt` **(obrigatório)**: `string` (date-time)
- `dataUsageLimitMBytes`: `integer` (int64) ex: `1024` - (Optional) data usage limit in megabytes
- `expired` **(obrigatório)**: `boolean` - Whether the voucher has been expired and can no longer be used to authorize network access
- `expiresAt`: `string` (date-time) - (Optional) timestamp when the voucher will become expired. All guests using the voucher will be unauthorized from network access
- `id` **(obrigatório)**: `string` (uuid)
- `name` **(obrigatório)**: `string` ex: `hotel-guest` - Voucher note, may contain duplicate values across multiple vouchers
- `rxRateLimitKbps`: `integer` (int64) ex: `1000` - (Optional) download rate limit in kilobits per second
- `timeLimitMinutes` **(obrigatório)**: `integer` (int64) ex: `1440` - How long (in minutes) the voucher will provide access to the network since authorization of the first guest. Subsequently connected guests, if allowed, will …
- `txRateLimitKbps`: `integer` (int64) ex: `1000` - (Optional) upload rate limit in kilobits per second

<details><summary>Exemplo cURL</summary>

```bash
# Local
curl -X GET "https://$UNIFI_HOST/proxy/network/integration/v1/sites/{siteId}/hotspot/vouchers/{voucherId}" \
     -H "X-API-KEY: $UNIFI_API_KEY"
```
```bash
# Remoto (Cloud Connector)
curl -X GET "https://api.ui.com/v1/connector/consoles/$CONSOLE_ID/network/integration/v1/sites/{siteId}/hotspot/vouchers/{voucherId}" \
     -H "X-API-Key: $UNIFI_SM_KEY"
```
</details>


### Delete Voucher

`DELETE /v1/sites/{siteId}/hotspot/vouchers/{voucherId}`  ·  operationId: `deleteVoucher`

Remove a specific Hotspot voucher.

**Parâmetros**

| Parâmetro | Em | Obrig. | Tipo | Descrição |
|---|---|---|---|---|
| `voucherId` | path | sim | string (uuid) |  |
| `siteId` | path | sim | string (uuid) |  |

**Resposta 200** - OK

- `vouchersDeleted`: `integer` (int64)

<details><summary>Exemplo cURL</summary>

```bash
# Local
curl -X DELETE "https://$UNIFI_HOST/proxy/network/integration/v1/sites/{siteId}/hotspot/vouchers/{voucherId}" \
     -H "X-API-KEY: $UNIFI_API_KEY"
```
```bash
# Remoto (Cloud Connector)
curl -X DELETE "https://api.ui.com/v1/connector/consoles/$CONSOLE_ID/network/integration/v1/sites/{siteId}/hotspot/vouchers/{voucherId}" \
     -H "X-API-Key: $UNIFI_SM_KEY"
```
</details>
