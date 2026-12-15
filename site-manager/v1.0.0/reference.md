# UniFi Site Manager API - v1.0.0 - Referência

> Espelho automático de [`developer.ui.com/site-manager/v1.0.0`](https://developer.ui.com/site-manager/v1.0.0).
> OpenAPI `3.0.3` · 13 operações em 10 paths · atualizado na origem em `2026-12-15T06:00:17.104Z`.
> Autenticação: header `X-API-Key`.

**OpenAPI completo (fonte da verdade):** [`openapi.json`](./openapi.json)

## cloud-connector

Forward a request through the cloud to a UniFi application running on a specific console, using that application's own API.

One passthrough route per HTTP method: the path after the console ID is sent on to the console unchanged, and the application's response is returned as-is. Use it to reach Network, Protect and the other per-console APIs without a direct connection to the site.

Access is granted per console and per application, and the same grant covers reads and writes - there is no read-only mode for this surface. Each console is rate-limited independently, requests must finish within 25 seconds, and response bodies are capped.

## Índice de endpoints

| Categoria | Método | Path | Operação |
|---|---|---|---|
| Hosts & Sites | `GET` | `/v1/devices` | List Devices |
| Hosts & Sites | `GET` | `/v1/hosts` | List Hosts |
| Hosts & Sites | `GET` | `/v1/hosts/{id}` | Get Host by ID |
| Hosts & Sites | `GET` | `/v1/sites` | List Sites |
| ISP Metrics | `GET` | `/v1/isp-metrics/{type}` | Get ISP Metrics |
| ISP Metrics | `POST` | `/v1/isp-metrics/{type}/query` | Query ISP Metrics |
| SD-WAN Configs | `GET` | `/v1/sd-wan-configs` | List SD-WAN Configs |
| SD-WAN Configs | `POST` | `/v1/sd-wan-configs` | Create SD-WAN Config |
| SD-WAN Configs | `GET` | `/v1/sd-wan-configs/{id}` | Get SD-WAN Config by ID |
| SD-WAN Configs | `PUT` | `/v1/sd-wan-configs/{id}` | Update SD-WAN Config |
| SD-WAN Configs | `DELETE` | `/v1/sd-wan-configs/{id}` | Delete SD-WAN Config |
| SD-WAN Configs | `GET` | `/v1/sd-wan-configs/{id}/status` | Get SD-WAN Config Status |
| Endpoints | `GET` | `/v1/whoami` | Get API Key Access |


---

## Hosts & Sites

The read-only inventory: the consoles (hosts) in the organization, the sites configured on them, and the devices adopted at those sites.

This is the starting point for most integrations - other endpoints address targets by the host and site IDs returned here. Devices can be filtered to a single host or listed across the organization.


### List Devices

`GET https://api.ui.com/v1/devices`  ·  operationId: `listDevices`

Retrieves a list of UniFi devices managed by hosts where the UI account making the API call is the owner or a super admin. 

**Note**: The structure of the `devices.uidb` field may vary depending on the UniFi OS or Network Server version. The example provided is based on UniFi OS 4.1.13.

**Parâmetros**

| Parâmetro | Em | Obrig. | Tipo | Descrição |
|---|---|---|---|---|
| `hostIds[]` | query | não | array | List of host IDs to filter the results |
| `time` | query | não | string | Last processed timestamp of devices in RFC3339 format |
| `pageSize` | query | não | string | Number of items to return per page |
| `nextToken` | query | não | string | Token for pagination to retrieve the next set of results |

**Resposta 200** - 200

- `code`: Error code from upstream
- `data`: `array` - Generic response data, specific schema depends on the endpoint
  - _array de_ `object`:
    - `hostId`: `string` - Unique identifier of the host device
    - `hostName`: `string` - Name of the host device
    - `devices`: `array` - Array of devices managed by this host
      - _array de_ `object`:
        - `id`: `string` - Unique identifier of the device
        - `mac`: `string` - MAC address of the device
        - `name`: `string` - User-defined name of the device
        - `model`: `string` - Model name of the device
        - `shortname`: `string` - Short identifier of the device model (e.g., UDMPROSE)
        - `ip`: `string` - IP address of the device
        - `productLine`: `string` nullable - Product line of the device (network, protect, etc.)
        - `status`: `string` - Current connection status of the device (online, offline, etc.)
        - `version`: `string` - Current firmware version of the device
        - `firmwareStatus`: `string` - Status of device firmware (upToDate, updateAvailable, etc.)
        - `updateAvailable`: `string` nullable - Version of firmware update available for the device, if any
        - `isConsole`: `boolean` nullable - Indicates if the device is a console device
        - `isManaged`: `boolean` nullable - Indicates if the device is managed by the controller
        - `startupTime`: `string` (date-time) nullable - Time when the device was last started in RFC3339 format
        - `adoptionTime`: `string` nullable - Time when the device was adopted in RFC3339 format
        - `note`: `string` nullable - User-defined notes for the device
        - `uidb`: UI-specific metadata including images and identifiers
    - `updatedAt`: `string` (date-time) - Last update time in RFC3339 format
- `httpStatusCode`: `integer` - HTTP status code
- `traceId`: `string` - Request trace identifier
- `nextToken`: `string` - Pagination token for fetching the next set of results

**Erros possíveis:** `400`, `401`, `429`, `500`, `502`

<details><summary>Exemplo cURL</summary>

```bash
# Cloud
curl -X GET "https://api.ui.com/v1/devices" \
     -H "X-API-Key: $UNIFI_SM_KEY"
```
</details>


### List Hosts

`GET https://api.ui.com/v1/hosts`  ·  operationId: `listHosts`

Retrieves a list of all hosts associated with the UI account making the API call. 

**Note**: The structure of `userData` and `reportedState` fields may vary depending on the UniFi OS or Network Server version. The example provided is based on UniFi OS 4.1.13.

**Parâmetros**

| Parâmetro | Em | Obrig. | Tipo | Descrição |
|---|---|---|---|---|
| `pageSize` | query | não | string | Number of items to return per page |
| `nextToken` | query | não | string | Token for pagination to retrieve the next set of results |

**Resposta 200** - 200

- `code`: Error code from upstream
- `data`: `array` - Generic response data, specific schema depends on the endpoint
  - _array de_ `object`:
    - `id`: `string` - Unique identifier of the host device
    - `hardwareId`: `string` - Hardware identifier of the device
    - `type`: `string` - Type of the device (console, network-server)
    - `ipAddress`: `string` - Current IP address of the device
    - `owner`: `boolean` - Indicates if the current user is the owner of this device
    - `isBlocked`: `boolean` - Indicates if the device is blocked from cloud access
    - `registrationTime`: `string` (date-time) - Time in RFC3339 format when the device was registered to the cloud
    - `lastConnectionStateChange`: `string` (date-time) - Time in RFC3339 format when the connection state last changed
    - `latestBackupTime`: `string` (date-time) - Time in RFC3339 format of the latest device backup
    - `userData`: User-specific data associated with the device including permissions and role information
    - `reportedState`: Device's reported state information
- `httpStatusCode`: `integer` - HTTP status code
- `traceId`: `string` - Request trace identifier
- `nextToken`: `string` - Pagination token for fetching the next set of results

**Erros possíveis:** `401`, `429`, `500`, `502`

<details><summary>Exemplo cURL</summary>

```bash
# Cloud
curl -X GET "https://api.ui.com/v1/hosts" \
     -H "X-API-Key: $UNIFI_SM_KEY"
```
</details>


### Get Host by ID

`GET https://api.ui.com/v1/hosts/{id}`  ·  operationId: `getHostByID`

Retrieves detailed information about a specific host by ID. 

**Note**: The structure of the `userData` and `reportedState` fields may vary depending on the UniFi OS or Network Server version. The example provided is based on UniFi OS 4.1.13.

**Parâmetros**

| Parâmetro | Em | Obrig. | Tipo | Descrição |
|---|---|---|---|---|
| `id` | path | sim | string | Unique identifier of the host |

**Resposta 200** - 200

- `data`: `object` - Generic response data, specific schema depends on the endpoint
  - `id`: `string` - Unique identifier of the host device
  - `hardwareId`: `string` - Hardware identifier of the device
  - `type`: `string` - Type of the device (console, network-server)
  - `ipAddress`: `string` - Current IP address of the device
  - `owner`: `boolean` - Indicates if the current user is the owner of this device
  - `isBlocked`: `boolean` - Indicates if the device is blocked from cloud access
  - `registrationTime`: `string` (date-time) - Time in RFC3339 format when the device was registered to the cloud
  - `lastConnectionStateChange`: `string` (date-time) - Time in RFC3339 format when the connection state last changed
  - `latestBackupTime`: `string` (date-time) - Time in RFC3339 format of the latest device backup
  - `userData`: User-specific data associated with the device including permissions and role information
  - `reportedState`: Device's reported state information
- `httpStatusCode`: `integer` - HTTP status code
- `traceId`: `string` - Request trace identifier

**Erros possíveis:** `401`, `404`, `429`, `500`, `502`

<details><summary>Exemplo cURL</summary>

```bash
# Cloud
curl -X GET "https://api.ui.com/v1/hosts/{id}" \
     -H "X-API-Key: $UNIFI_SM_KEY"
```
</details>


### List Sites

`GET https://api.ui.com/v1/sites`  ·  operationId: `listSites`

Retrieves a list of all sites (from hosts running the UniFi Network application) associated with the UI account making the API call. 

**Note**: The structure of the `meta` and `statistics` fields may vary depending on the UniFi Network version. The example provided is based on UniFi OS 4.1.13.

**Parâmetros**

| Parâmetro | Em | Obrig. | Tipo | Descrição |
|---|---|---|---|---|
| `pageSize` | query | não | string | Number of items to return per page |
| `nextToken` | query | não | string | Token for pagination to retrieve the next set of results |

**Resposta 200** - 200

- `code`: Error code from upstream
- `data`: `array` - Generic response data, specific schema depends on the endpoint
  - _array de_ `object`:
    - `siteId`: `string` - Unique identifier of the site
    - `hostId`: `string` - Unique identifier of the host device managing this site
    - `meta`: Site metadata including name, description, timezone, and gateway MAC address. Structure may vary depending on the UniFi Network version
    - `statistics`: Site statistics including device counts, client counts, and network performance metrics. Structure may vary depending on the UniFi Network version
    - `permission`: `string` - Permission level of the current user for this site (admin, readonly, etc.)
    - `isOwner`: `boolean` - Indicates if the current user is the owner of this site
- `httpStatusCode`: `integer` - HTTP status code
- `traceId`: `string` - Request trace identifier
- `nextToken`: `string` - Pagination token for fetching the next set of results

**Erros possíveis:** `401`, `429`, `500`, `502`

<details><summary>Exemplo cURL</summary>

```bash
# Cloud
curl -X GET "https://api.ui.com/v1/sites" \
     -H "X-API-Key: $UNIFI_SM_KEY"
```
</details>


---

## ISP Metrics

WAN performance and uptime measurements for the organization's internet connections, aggregated into 5-minute or 1-hour buckets.

Two shapes for the same data: a GET for a single metric type over a time range, and a POST query for pulling several sites or longer windows in one call. The POST is a read - it uses a request body only because the selection can be large. Results are paginated.


### Get ISP Metrics

`GET https://api.ui.com/v1/isp-metrics/{type}`  ·  operationId: `getISPMetrics`

Retrieves ISP metrics data for all sites linked to the UI account's API key. 5-minute interval metrics are available for at least 24 hours, and 1-hour interval metrics are available for at least 30 days.

**Parâmetros**

| Parâmetro | Em | Obrig. | Tipo | Descrição |
|---|---|---|---|---|
| `type` | path | sim | string | Specifies whether metrics are returned using `5m` or `1h` intervals |
| `beginTimestamp` | query | não | string | The earliest timestamp to retrieve data from (RFC3339 format) |
| `endTimestamp` | query | não | string | The latest timestamp to retrieve data up to (RFC3339 format) |
| `duration` | query | não | string | Specifies the time range of metrics to retrieve, starting from when the request is made. Supports `24h` for 5-minute metrics, and `7d` or `30d` for 1-hour metrics. This parameter **cannot** be used with `beginTimestamp` or `endTimestamp`. |

**Resposta 200** - 200

- `data`: `array` - Generic response data, specific schema depends on the endpoint
  - _array de_ `object`:
    - `metricType`: `string`
    - `periods`: `array`
      - _array de_ `object`:
        - `data`: `object`
          - `wan`: `object`
        - `metricTime`: `string` (date-time)
        - `version`: `string`
    - `hostId`: `string`
    - `siteId`: `string`
- `httpStatusCode`: `integer` - HTTP status code
- `traceId`: `string` - Request trace identifier

**Erros possíveis:** `400`, `401`, `429`, `500`, `502`

<details><summary>Exemplo cURL</summary>

```bash
# Cloud
curl -X GET "https://api.ui.com/v1/isp-metrics/{type}" \
     -H "X-API-Key: $UNIFI_SM_KEY"
```
</details>


### Query ISP Metrics

`POST https://api.ui.com/v1/isp-metrics/{type}/query`  ·  operationId: `queryISPMetrics`

Retrieves ISP metrics data based on specific query parameters. 5-minute interval metrics are available for at least 24 hours, and 1-hour interval metrics are available for at least 30 days. 

**Note:** If the UI account lacks access to all requested sites, a 502 error is returned. If partial access is granted, the response will include `status: partialSuccess`.

**Parâmetros**

| Parâmetro | Em | Obrig. | Tipo | Descrição |
|---|---|---|---|---|
| `type` | path | sim | string | Specifies whether metrics are returned using `5m` or `1h` intervals |

**Corpo da requisição** (`application/json`)

- `sites`: `array`
  - _array de_ `object`:
    - `beginTimestamp`: `string` (date-time)
    - `hostId` **(obrigatório)**: `string`
    - `endTimestamp`: `string` (date-time)
    - `siteId` **(obrigatório)**: `string`

**Resposta 200** - 200

- `data`: `object` nullable - Generic response data, specific schema depends on the endpoint
  - `metrics`: `array`
    - _array de_ `object`:
      - `metricType`: `string`
      - `periods`: `array`
        - _array de_ `object`:
          - `data`: `object`
          - `metricTime`: `string` (date-time)
          - `version`: `string`
      - `hostId`: `string`
      - `siteId`: `string`
  - `message`: `string` nullable
  - `status`: `string` nullable
- `httpStatusCode`: `integer` - HTTP status code
- `traceId`: `string` - Request trace identifier

**Erros possíveis:** `400`, `401`, `429`, `500`, `502`

<details><summary>Exemplo cURL</summary>

```bash
# Cloud
curl -X POST "https://api.ui.com/v1/isp-metrics/{type}/query" \
     -H "X-API-Key: $UNIFI_SM_KEY" \
     -H "Content-Type: application/json" -d '{ ... }'
```
</details>


---

## SD-WAN Configs

Site-to-site connectivity between the organization's networks: SD-WAN hub & spoke topologies and S2S-VPN meshes.

A configuration names the participating hosts, sites and networks, and is deployed as one unit. The `type` field selects the fabric (`sdwan-hbsp` or `s2s-vpn`) and is fixed once created. Deployment is asynchronous, so read the status endpoint for per-hub and per-spoke progress rather than inferring success from the write response.


### List SD-WAN Configs

`GET https://api.ui.com/v1/sd-wan-configs`  ·  operationId: `listSDWanConfigs`

Retrieves a list of all SD-WAN configurations associated with the UI account making the API call.

**Resposta 200** - 200

- `data`: `array` - Generic response data, specific schema depends on the endpoint
  - _array de_ `object`:
    - `id`: `string` - Unique identifier of the SD-WAN config
    - `name`: `string` - Name of the SD-WAN config
    - `type`: `string` enum: sdwan-hbsp - Type of SD-WAN config - Currently only supports sdwan-hbsp
- `httpStatusCode`: `integer` - HTTP status code
- `traceId`: `string` - Request trace identifier

**Erros possíveis:** `401`, `429`, `500`, `502`

<details><summary>Exemplo cURL</summary>

```bash
# Cloud
curl -X GET "https://api.ui.com/v1/sd-wan-configs" \
     -H "X-API-Key: $UNIFI_SM_KEY"
```
</details>


### Create SD-WAN Config

`POST https://api.ui.com/v1/sd-wan-configs`  ·  operationId: `createSDWanConfig`

$3a

**Corpo da requisição** (`application/json`)

- _um de (variantes):_
  - **variante**:
    - `type` **(obrigatório)**: `string` enum: sdwan-hbsp - Fabric type. Immutable after creation.
    - `name` **(obrigatório)**: `string` - Name of the config.
    - `variant` **(obrigatório)**: `string` enum: single, failover, distributed - Hub topology.
    - `settings` **(obrigatório)**: `object` - Advanced settings
      - `hubsInterconnect`: `boolean` nullable
      - `spokeToHubTunnelsMode` **(obrigatório)**: `string` enum: maxResiliency, redundant, scalable - Tunnel mode between spokes and hubs.
      - `spokesAutoScaleAndNatEnabled`: `boolean` - Auto-assigns subnet and routes; otherwise, users enter them manually.
      - `spokesAutoScaleAndNatRange`: `string` nullable - Subnet in CIDR format, e.g. 172.16.0.0/12. Required when spokesAutoScaleAndNatEnabled is true.
      - `spokesIsolate`: `boolean` - Setting for NET: Spokes can reach hubs but not other spokes.
      - `spokeStandardSettingsEnabled`: `boolean` - Enable spoke standard settings
      - `spokeStandardSettingsValues`: `object` nullable - Spoke standard settings
        - `primaryWan`: `string` nullable - Example: 'WAN'
        - `wanFailover`: `boolean` nullable - Use fail over WAN.
      - `spokeToHubRouting`: `string` nullable enum: custom, geo - How spokes choose a hub. Required for the distributed variant.
    - `hubs` **(obrigatório)**: `array` - Use 1 hub for single, 2–3 for failover, or 2–20 for distributed.
      - _array de_ `object`:
        - `hostId` **(obrigatório)**: `string` - Host identifier of the console that owns the site.
        - `siteId` **(obrigatório)**: `string` - Site identifier.
        - `networkIds`: `array` - Ids of networks on this site to include in the fabric. Each hub needs at least one network or route.
          - _array de_ `string`:
            - `string`
        - `routes`: `array` - Subnets in CIDR format, e.g. 10.0.0.0/24.
          - _array de_ `string`:
            - `string`
        - `primaryWan` **(obrigatório)**: `string` - Primary WAN interface, e.g. WAN.
        - `wanFailover`: `boolean` - Use the failover WAN. Defaults to false.
    - `spokes` **(obrigatório)**: `array` - At least one spoke.
      - _array de_ `object`:
        - `hostId` **(obrigatório)**: `string` - Host identifier of the console that owns the site.
        - `siteId` **(obrigatório)**: `string` - Site identifier.
        - `networkIds`: `array` - Ids of networks on this site to include in the fabric. Each spoke needs networks in standard mode, or routes when auto-scale NAT is enabled.
          - _array de_ `string`:
            - `string`
        - `routes`: `array` - Subnets in CIDR format, e.g. 10.0.0.0/24.
          - _array de_ `string`:
            - `string`
        - `primaryWan` **(obrigatório)**: `string` - Primary WAN interface, e.g. WAN.
        - `wanFailover`: `boolean` - Use the failover WAN. Defaults to false.
        - `hubsPriority`: `array` - Hub order for this spoke. Only for the distributed variant with spokeToHubRouting set to custom.
          - _array de_ `string`:
            - `string`
  - **variante**:
    - `type` **(obrigatório)**: `string` enum: s2s-vpn - Fabric type. Immutable after creation.
    - `name` **(obrigatório)**: `string` - Name of the config.
    - `hosts` **(obrigatório)**: `array` - At least one host. The config needs at least two networks in total.
      - _array de_ `object`:
        - `hostId` **(obrigatório)**: `string` - Host identifier of the console.
        - `hostName`: `string` - Host name.
        - `sites` **(obrigatório)**: `array` - At least one site per host.
          - _array de_ `object`:
            - `siteId` **(obrigatório)**: `string` - Site identifier.
            - `siteName`: `string` - Site name.
            - `customMtu`: `integer` nullable - Optional custom MTU; omitted when unset
            - `ipv4MssClamp`: `object` nullable - Optional IPv4 MSS clamp; omitted when unset
              - `settingPreference`: `string` enum: CUSTOM, DISABLED
              - `value`: `integer` nullable - MSS value; present when settingPreference is CUSTOM
            - `networks` **(obrigatório)**: `array` - At least one network per site.
              - _array de_ `object`:

**Resposta 201** - 201

- `data`: The saved config. Its shape depends on type.
  - _um de (variantes):_
    - **variante**:
      - `id`: `string` - Unique identifier of the SD-WAN config
      - `name`: `string` - Name of the SD-WAN config
      - `type`: `string` enum: sdwan-hbsp - Fabric type.
      - `variant`: `string` enum: distributed, failover, single - Variant of SD-WAN configuration
      - `settings`: `object` - Advanced settings
        - `hubsInterconnect`: `boolean` nullable
        - `spokeToHubTunnelsMode`: `string` enum: maxResiliency, redundant, scalable
        - `spokesAutoScaleAndNatEnabled`: `boolean` - Auto-assigns subnet and routes; otherwise, users enter them manually.
        - `spokesAutoScaleAndNatRange`: `string` nullable - Subnet in CIDR format, Example: 172.16.0.0/12
        - `spokesIsolate`: `boolean` - Setting for NET: Spokes can reach hubs but not other spokes.
        - `spokeStandardSettingsEnabled`: `boolean` - Enable spoke standard settings
        - `spokeStandardSettingsValues`: `object` nullable - Spoke standard settings
          - `primaryWan`: `string` nullable - Example: 'WAN'
          - `wanFailover`: `boolean` nullable - Use fail over WAN.
        - `spokeToHubRouting`: `string` nullable enum: custom, geo
      - `hubs`: `array`
        - _array de_ `object`:
          - `id`: `string`
          - `hostId`: `string`
          - `siteId`: `string`
          - `networkIds`: `array` - Ids of networks belonging to the hub
            - _array de_ `string`:
          - `routes`: `array` - Subnets in CIDR format: 10.0.0.0/24
            - _array de_ `string`:
          - `primaryWan`: `string` - Example: 'WAN'
          - `wanFailover`: `boolean` - Use fail over WAN.
      - `spokes`: `array`
        - _array de_ `object`:
          - `id`: `string`
          - `hostId`: `string`
          - `siteId`: `string`
          - `networkIds`: `array` - Ids of networks belonging to the spoke
            - _array de_ `string`:
          - `routes`: `array` - Subnets in CIDR format: 10.0.0.0/24
            - _array de_ `string`:
          - `primaryWan`: `string` - Example: 'WAN'
          - `wanFailover`: `boolean` - Use fail over WAN.
          - `hubsPriority`: `array` - Non-null for distributed topology and spokeToHubRouting=custom
            - _array de_ `string`:
    - **variante**:
      - `id`: `string` - Unique identifier of the config.
      - `name`: `string` - Name of the config.
      - `type`: `string` enum: s2s-vpn - Fabric type.
      - `orgId`: `string` - Organization identifier. Present for organization keys.
      - `hosts`: `array` - Hosts in the mesh.
        - _array de_ `object`:
          - `hostId`: `string` - Host identifier.
          - `hostName`: `string` - Host name.
          - `sites`: `array`
            - _array de_ `object`:
      - `devices`: `array` - Same content as hosts, under the earlier field names. Kept for backward compatibility; prefer hosts.
        - _array de_ `object`:
          - `hostId`: `string` - Host identifier.
          - `deviceName`: `string` - Host name.
          - `sites`: `array`
            - _array de_ `object`:
      - `underlays`: `array` - Underlay links. Omitted when empty.
        - _array de_ `object`:
          - `id`: `string` - Underlay identifier.
          - `name`: `string` - Underlay name.
          - `fromSite`: `object`
            - `globalSiteId`: `string` - {hostId}_{siteId} of the site.
            - `networkId`: `string` - Network identifier.
            - `ipAddress`: `string` - Endpoint IP address.
          - `toSite`: `object`
            - `globalSiteId`: `string` - {hostId}_{siteId} of the site.
            - `networkId`: `string` - Network identifier.
            - `ipAddress`: `string` - Endpoint IP address.
- `httpStatusCode`: `integer` - HTTP status code
- `traceId`: `string` - Request trace identifier

**Erros possíveis:** `400`, `401`, `403`, `429`, `500`, `502`, `504`

<details><summary>Exemplo cURL</summary>

```bash
# Cloud
curl -X POST "https://api.ui.com/v1/sd-wan-configs" \
     -H "X-API-Key: $UNIFI_SM_KEY" \
     -H "Content-Type: application/json" -d '{ ... }'
```
</details>


### Get SD-WAN Config by ID

`GET https://api.ui.com/v1/sd-wan-configs/{id}`  ·  operationId: `getSDWanConfigByID`

Retrieves detailed information about a specific SD-WAN configuration by ID.

**Parâmetros**

| Parâmetro | Em | Obrig. | Tipo | Descrição |
|---|---|---|---|---|
| `id` | path | sim | string | Unique identifier of the SD-WAN configuration |

**Resposta 200** - 200

- `data`: `object` nullable - Generic response data, specific schema depends on the endpoint
  - `id`: `string` - Unique identifier of the SD-WAN config
  - `name`: `string` - Name of the SD-WAN config
  - `type`: `string` enum: sdwan-hbsp - Type of SD-WAN config - Currently only supports sdwan-hbsp
  - `variant`: `string` enum: distributed, failover, single - Variant of SD-WAN configuration
  - `settings`: `object` - Advanced settings
    - `hubsInterconnect`: `boolean` nullable
    - `spokeToHubTunnelsMode`: `string` enum: maxResiliency, redundant, scalable
    - `spokesAutoScaleAndNatEnabled`: `boolean` - Auto-assigns subnet and routes; otherwise, users enter them manually.
    - `spokesAutoScaleAndNatRange`: `string` nullable - Subnet in CIDR format, Example: 172.16.0.0/12
    - `spokesIsolate`: `boolean` - Setting for NET: Spokes can reach hubs but not other spokes.
    - `spokeStandardSettingsEnabled`: `boolean` - Enable spoke standard settings
    - `spokeStandardSettingsValues`: `object` nullable - Spoke standard settings
      - `primaryWan`: `string` nullable - Example: 'WAN'
      - `wanFailover`: `boolean` nullable - Use fail over WAN.
    - `spokeToHubRouting`: `string` nullable enum: custom, geo
  - `hubs`: `array`
    - _array de_ `object`:
      - `id`: `string`
      - `hostId`: `string`
      - `siteId`: `string`
      - `networkIds`: `array` - Ids of networks belonging to the hub
        - _array de_ `string`:
          - `string`
      - `routes`: `array` - Subnets in CIDR format: 10.0.0.0/24
        - _array de_ `string`:
          - `string`
      - `primaryWan`: `string` - Example: 'WAN'
      - `wanFailover`: `boolean` - Use fail over WAN.
  - `spokes`: `array`
    - _array de_ `object`:
      - `id`: `string`
      - `hostId`: `string`
      - `siteId`: `string`
      - `networkIds`: `array` - Ids of networks belonging to the spoke
        - _array de_ `string`:
          - `string`
      - `routes`: `array` - Subnets in CIDR format: 10.0.0.0/24
        - _array de_ `string`:
          - `string`
      - `primaryWan`: `string` - Example: 'WAN'
      - `wanFailover`: `boolean` - Use fail over WAN.
      - `hubsPriority`: `array` - Non-null for distributed topology and spokeToHubRouting=custom
        - _array de_ `string`:
          - `string`
- `httpStatusCode`: `integer` - HTTP status code
- `traceId`: `string` - Request trace identifier

**Erros possíveis:** `401`, `404`, `429`, `500`, `502`

<details><summary>Exemplo cURL</summary>

```bash
# Cloud
curl -X GET "https://api.ui.com/v1/sd-wan-configs/{id}" \
     -H "X-API-Key: $UNIFI_SM_KEY"
```
</details>


### Update SD-WAN Config

`PUT https://api.ui.com/v1/sd-wan-configs/{id}`  ·  operationId: `updateSDWanConfig`

$3b

**Parâmetros**

| Parâmetro | Em | Obrig. | Tipo | Descrição |
|---|---|---|---|---|
| `id` | path | sim | string | Unique identifier of the configuration (SD-WAN or S2S-VPN) |

**Corpo da requisição** (`application/json`)

- `type`: `string` enum: sdwan-hbsp, s2s-vpn - Fabric type discriminator. Immutable after creation.
- `name`: `string` - Name of the config
- `variant`: `string` enum: distributed, failover, single - Variant of SD-WAN configuration
- `settings`: `object` nullable - Advanced settings
  - `hubsInterconnect`: `boolean` nullable
  - `spokeToHubTunnelsMode`: `string` enum: maxResiliency, redundant, scalable
  - `spokesAutoScaleAndNatEnabled`: `boolean` - Auto-assigns subnet and routes; otherwise, users enter them manually.
  - `spokesAutoScaleAndNatRange`: `string` nullable - Subnet in CIDR format, Example: 172.16.0.0/12
  - `spokesIsolate`: `boolean` - Setting for NET: Spokes can reach hubs but not other spokes.
  - `spokeStandardSettingsEnabled`: `boolean` - Enable spoke standard settings
  - `spokeStandardSettingsValues`: `object` nullable - Spoke standard settings
    - `primaryWan`: `string` nullable - Example: 'WAN'
    - `wanFailover`: `boolean` nullable - Use fail over WAN.
  - `spokeToHubRouting`: `string` nullable enum: custom, geo
- `hubs`: `array` - Hub entries (sdwan-hbsp only)
  - _array de_ `object`:
    - `hostId`: `string` - Host identifier
    - `siteId`: `string` - Site identifier
    - `networkIds`: `array` - Ids of networks belonging to this hub/spoke
      - _array de_ `string`:
        - `string`
    - `routes`: `array` - Subnets in CIDR format: 10.0.0.0/24
      - _array de_ `string`:
        - `string`
    - `primaryWan`: `string` - Example: 'WAN'
    - `wanFailover`: `boolean` - Use fail over WAN.
    - `hubsPriority`: `array` - Spoke-only; non-null for distributed topology and spokeToHubRouting=custom
      - _array de_ `string`:
        - `string`
- `spokes`: `array` - Spoke entries (sdwan-hbsp only)
  - _array de_ `object`:
    - `hostId`: `string` - Host identifier
    - `siteId`: `string` - Site identifier
    - `networkIds`: `array` - Ids of networks belonging to this hub/spoke
      - _array de_ `string`:
        - `string`
    - `routes`: `array` - Subnets in CIDR format: 10.0.0.0/24
      - _array de_ `string`:
        - `string`
    - `primaryWan`: `string` - Example: 'WAN'
    - `wanFailover`: `boolean` - Use fail over WAN.
    - `hubsPriority`: `array` - Spoke-only; non-null for distributed topology and spokeToHubRouting=custom
      - _array de_ `string`:
        - `string`
- `hosts`: `array` - Host entries (s2s-vpn only)
  - _array de_ `object`:
    - `hostId`: `string` - Host identifier (upstream deviceId)
    - `hostName`: `string`
    - `sites`: `array`
      - _array de_ `object`:
        - `siteId`: `string`
        - `siteName`: `string`
        - `customMtu`: `integer` nullable - Optional custom MTU; omitted when unset
        - `ipv4MssClamp`: `object` nullable - Optional IPv4 MSS clamp; omitted when unset
          - `settingPreference`: `string` enum: CUSTOM, DISABLED
          - `value`: `integer` nullable - MSS value; present when settingPreference is CUSTOM
        - `networks`: `array`
          - _array de_ `object`:
            - `networkId`: `string`
            - `networkName`: `string`
            - `subnet`: `string`
            - `paused`: `boolean`

**Resposta 200** - 200

- `data`: The saved config. Its shape depends on type.
  - _um de (variantes):_
    - **variante**:
      - `id`: `string` - Unique identifier of the SD-WAN config
      - `name`: `string` - Name of the SD-WAN config
      - `type`: `string` enum: sdwan-hbsp - Fabric type.
      - `variant`: `string` enum: distributed, failover, single - Variant of SD-WAN configuration
      - `settings`: `object` - Advanced settings
        - `hubsInterconnect`: `boolean` nullable
        - `spokeToHubTunnelsMode`: `string` enum: maxResiliency, redundant, scalable
        - `spokesAutoScaleAndNatEnabled`: `boolean` - Auto-assigns subnet and routes; otherwise, users enter them manually.
        - `spokesAutoScaleAndNatRange`: `string` nullable - Subnet in CIDR format, Example: 172.16.0.0/12
        - `spokesIsolate`: `boolean` - Setting for NET: Spokes can reach hubs but not other spokes.
        - `spokeStandardSettingsEnabled`: `boolean` - Enable spoke standard settings
        - `spokeStandardSettingsValues`: `object` nullable - Spoke standard settings
          - `primaryWan`: `string` nullable - Example: 'WAN'
          - `wanFailover`: `boolean` nullable - Use fail over WAN.
        - `spokeToHubRouting`: `string` nullable enum: custom, geo
      - `hubs`: `array`
        - _array de_ `object`:
          - `id`: `string`
          - `hostId`: `string`
          - `siteId`: `string`
          - `networkIds`: `array` - Ids of networks belonging to the hub
            - _array de_ `string`:
          - `routes`: `array` - Subnets in CIDR format: 10.0.0.0/24
            - _array de_ `string`:
          - `primaryWan`: `string` - Example: 'WAN'
          - `wanFailover`: `boolean` - Use fail over WAN.
      - `spokes`: `array`
        - _array de_ `object`:
          - `id`: `string`
          - `hostId`: `string`
          - `siteId`: `string`
          - `networkIds`: `array` - Ids of networks belonging to the spoke
            - _array de_ `string`:
          - `routes`: `array` - Subnets in CIDR format: 10.0.0.0/24
            - _array de_ `string`:
          - `primaryWan`: `string` - Example: 'WAN'
          - `wanFailover`: `boolean` - Use fail over WAN.
          - `hubsPriority`: `array` - Non-null for distributed topology and spokeToHubRouting=custom
            - _array de_ `string`:
    - **variante**:
      - `id`: `string` - Unique identifier of the config.
      - `name`: `string` - Name of the config.
      - `type`: `string` enum: s2s-vpn - Fabric type.
      - `orgId`: `string` - Organization identifier. Present for organization keys.
      - `hosts`: `array` - Hosts in the mesh.
        - _array de_ `object`:
          - `hostId`: `string` - Host identifier.
          - `hostName`: `string` - Host name.
          - `sites`: `array`
            - _array de_ `object`:
      - `devices`: `array` - Same content as hosts, under the earlier field names. Kept for backward compatibility; prefer hosts.
        - _array de_ `object`:
          - `hostId`: `string` - Host identifier.
          - `deviceName`: `string` - Host name.
          - `sites`: `array`
            - _array de_ `object`:
      - `underlays`: `array` - Underlay links. Omitted when empty.
        - _array de_ `object`:
          - `id`: `string` - Underlay identifier.
          - `name`: `string` - Underlay name.
          - `fromSite`: `object`
            - `globalSiteId`: `string` - {hostId}_{siteId} of the site.
            - `networkId`: `string` - Network identifier.
            - `ipAddress`: `string` - Endpoint IP address.
          - `toSite`: `object`
            - `globalSiteId`: `string` - {hostId}_{siteId} of the site.
            - `networkId`: `string` - Network identifier.
            - `ipAddress`: `string` - Endpoint IP address.
- `httpStatusCode`: `integer` - HTTP status code
- `traceId`: `string` - Request trace identifier

**Erros possíveis:** `400`, `401`, `403`, `404`, `429`, `500`, `502`, `504`

<details><summary>Exemplo cURL</summary>

```bash
# Cloud
curl -X PUT "https://api.ui.com/v1/sd-wan-configs/{id}" \
     -H "X-API-Key: $UNIFI_SM_KEY" \
     -H "Content-Type: application/json" -d '{ ... }'
```
</details>


### Delete SD-WAN Config

`DELETE https://api.ui.com/v1/sd-wan-configs/{id}`  ·  operationId: `deleteSDWanConfig`

Deletes a fabric configuration by ID (SD-WAN hub & spoke or S2S-VPN mesh). Returns 204 with no body on success, 404 when no configuration matches the ID. Requires an API key with Site Manager **Read & Write** access; a Read Only key gets `403 Forbidden`. See Getting Started for how to create one.

**Parâmetros**

| Parâmetro | Em | Obrig. | Tipo | Descrição |
|---|---|---|---|---|
| `id` | path | sim | string | Unique identifier of the configuration (SD-WAN or S2S-VPN) |

**Resposta 204** - 204

**Erros possíveis:** `401`, `403`, `404`, `429`, `500`, `502`, `504`

<details><summary>Exemplo cURL</summary>

```bash
# Cloud
curl -X DELETE "https://api.ui.com/v1/sd-wan-configs/{id}" \
     -H "X-API-Key: $UNIFI_SM_KEY"
```
</details>


### Get SD-WAN Config Status

`GET https://api.ui.com/v1/sd-wan-configs/{id}/status`  ·  operationId: `getSDWanConfigStatus`

Retrieves the status of a specific SD-WAN configuration, including deployment progress, errors, and associated hubs.

**Parâmetros**

| Parâmetro | Em | Obrig. | Tipo | Descrição |
|---|---|---|---|---|
| `id` | path | sim | string | Unique identifier of the SD-WAN configuration |

**Resposta 200** - 200

- `data`: `object` nullable - Generic response data, specific schema depends on the endpoint
  - `id`: `string` - Unique identifier of the SD-WAN configuration
  - `fingerprint`: `string` - A unique identifier representing the current state of the configuration.
  - `updatedAt`: `integer` (int64) - The timestamp of the last update to the SD-WAN configuration.
  - `hubs`: `array` - List of hubs in SD-WAN configuration
    - _array de_ `object`:
      - `id`: `string` - Unique identifier of the hub
      - `hostId`: `string`
      - `siteId`: `string`
      - `name`: `string`
      - `primaryWanStatus`: `object`
        - `ip`: `string` - IP format: 10.0.0.1
        - `latency`: `number` (double) nullable
        - `internetIssues`: `array` - If WAN experience issues
          - _array de_ `object`:
        - `wanId`: `string`
      - `secondaryWanStatus`: `object`
        - `ip`: `string` - IP format: 10.0.0.1
        - `latency`: `number` (double) nullable
        - `internetIssues`: `array` - If WAN experience issues
          - _array de_ `object`:
        - `wanId`: `string`
      - `errors`: `array`
        - _array de_ `object`:
      - `warnings`: `array`
        - _array de_ `object`:
      - `numberOfTunnelsUsedByOtherFeatures`: `integer`
      - `networks`: `array`
        - _array de_ `object`:
          - `networkId`: `string`
          - `name`: `string`
          - `errors`: `array`
          - `warnings`: `array`
      - `routes`: `array`
        - _array de_ `object`:
          - `routeValue`: `string` - subnet in CIDR format: 10.0.0.0/24
          - `errors`: `array`
          - `warnings`: `array`
      - `applyStatus`: `string` enum: ok, creating, updating, removing, createFailed, updateFailed, removeFailed - The current status of the hub configuration application.
  - `spokes`: `array` - A list of spokes associated with the SD-WAN config.
    - _array de_ `object`:
      - `id`: `string`
      - `hostId`: `string`
      - `siteId`: `string`
      - `name`: `string`
      - `primaryWanStatus`: `object`
        - `ip`: `string` - IP format: 10.0.0.1
        - `latency`: `number` (double) nullable
        - `internetIssues`: `array` - If WAN experience issues
          - _array de_ `object`:
        - `wanId`: `string`
      - `secondaryWanStatus`: `object`
        - `ip`: `string` - IP format: 10.0.0.1
        - `latency`: `number` (double) nullable
        - `internetIssues`: `array` - If WAN experience issues
          - _array de_ `object`:
        - `wanId`: `string`
      - `errors`: `array`
        - _array de_ `object`:
      - `warnings`: `array`
        - _array de_ `object`:
      - `numberOfTunnelsUsedByOtherFeatures`: `integer`
      - `networks`: `array`
        - _array de_ `object`:
          - `networkId`: `string`
          - `name`: `string`
          - `errors`: `array` - A list of error messages related to the network, if any.
          - `warnings`: `array` - A list of warning messages related to the network, if any.
      - `routes`: `array`
        - _array de_ `object`:
          - `routeValue`: `string` - subnet in CIDR format: 10.0.0.0/24
          - `errors`: `array`
          - `warnings`: `array`
      - `connections`: `array`
        - _array de_ `object`:
          - `hubId`: `string`
          - `tunnels`: `array`
      - `applyStatus`: `string` enum: ok, creating, updating, removing, createFailed, updateFailed, removeFailed - The current status of the hub configuration application.
  - `lastGeneratedAt`: `integer` (int64) - The timestamp of the last generation of the SD-WAN configuration.
  - `generateStatus`: `string` enum: OK, GENERATING, GENERATE_FAILED - The status of the configuration generation process.
  - `errors`: `array` - A list of error messages related to the configuration, if any.
    - _array de_ `object`:
  - `warnings`: `array` - A list of warning messages related to the configuration, if any.
    - _array de_ `object`:
- `httpStatusCode`: `integer` - HTTP status code
- `traceId`: `string` - Request trace identifier

**Erros possíveis:** `401`, `404`, `429`, `500`, `502`

<details><summary>Exemplo cURL</summary>

```bash
# Cloud
curl -X GET "https://api.ui.com/v1/sd-wan-configs/{id}/status" \
     -H "X-API-Key: $UNIFI_SM_KEY"
```
</details>


---

## Endpoints


### Get API Key Access

`GET https://api.ui.com/v1/whoami`  ·  operationId: `whoami`

Returns the calling key's type, owner, granted scopes, and the API surfaces it can actually reach. Requires a valid key but no particular permission, so a caller can always establish what it is allowed to do instead of inferring it from denials. Reports only the credential presented on the request - it is not a listing of the account's other keys, which remains the SSO-authenticated keys API. The secret itself is never returned.

**Resposta 200** - 200

- `data`: `object` - Generic response data, specific schema depends on the endpoint
  - `key`: `object`
    - `id`: `string` - Display id of the calling key. Never the secret.
    - `type`: `string` enum: SITE_MANAGER, ORG, MOBILITY, ISP - API key type.
    - `expiresAt`: `string` (date-time) nullable - Expiry, or null when the key never expires.
  - `principal`: `object`
    - `orgId`: `string` nullable - Owning organization, or null for a personal key.
    - `userId`: `string` nullable - Owning user, when the key resolves to one.
  - `grants`: `object` - v1 authorization state. Empty for a v2 key, which reports keyGrants instead.
    - `appScope`: `array` - Application scopes granted to the key.
      - _array de_ `string`:
        - `string`
    - `hosts`: `object` - Console scope. Summarised, not enumerated.
      - `wildcard`: `boolean` - True when the scope is unrestricted rather than an enumerated set.
      - `count`: `integer` - Number of entries. Zero when Wildcard is true, or when nothing is scoped.
    - `scope`: `array` - Permission scopes. Enforced only on the Mobility and Carrier surfaces.
      - _array de_ `string`:
        - `string`
    - `subscriberGroups`: `object` - Subscriber-group scope of an ISP key. Summarised, not enumerated.
      - `wildcard`: `boolean` - True when the scope is unrestricted rather than an enumerated set.
      - `count`: `integer` - Number of entries. Zero when Wildcard is true, or when nothing is scoped.
  - `keyGrants`: `array` - Per-surface grants of a v2 key; absent for a v1 key.
    - _array de_ `object`:
      - `surface`: `string` enum: site-manager, connector, mobility, carrier
      - `access`: `string` enum: read, full
      - `apps`: `array`
        - _array de_ `string`:
          - `string`
      - `hosts`: `object` nullable - connector: console scope. Summarised, not enumerated.
        - `wildcard`: `boolean` - True when the scope is unrestricted rather than an enumerated set.
        - `count`: `integer` - Number of entries. Zero when Wildcard is true, or when nothing is scoped.
      - `scope`: `array`
        - _array de_ `string`:
          - `string`
      - `subscriberGroups`: `object` nullable - carrier: subscriber-group scope. Summarised, not enumerated.
        - `wildcard`: `boolean` - True when the scope is unrestricted rather than an enumerated set.
        - `count`: `integer` - Number of entries. Zero when Wildcard is true, or when nothing is scoped.
  - `reach`: `array`
    - _array de_ `object`:
      - `surface`: `string` enum: site-manager, connector, mobility, carrier
      - `allowed`: `boolean` - Whether this credential can reach the surface for at least one operation.
      - `reason`: `string` - Attributes a refusal to the grant that is missing. May be present alongside allowed=true. An empty value does not mean nothing is refused.
      - `applications`: `array` - Connector applications this credential may proxy to.
        - _array de_ `string`:
          - `string`
      - `verbs`: `array` - Granted Carrier operation scopes.
        - _array de_ `string`:
          - `string`
      - `writes`: `boolean` nullable - Whether the read/write axis permits writes. Absent only when not established, i.e. the surface is not reached.
- `httpStatusCode`: `integer` - HTTP status code
- `traceId`: `string` - Request trace identifier

**Erros possíveis:** `401`, `429`

<details><summary>Exemplo cURL</summary>

```bash
# Cloud
curl -X GET "https://api.ui.com/v1/whoami" \
     -H "X-API-Key: $UNIFI_SM_KEY"
```
</details>
