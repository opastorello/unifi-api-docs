# UniFi Site Manager API - v1.3.23 - Referência

> Espelho automático de [`developer.ui.com/innerspace/v1.3.23`](https://developer.ui.com/innerspace/v1.3.23).
> OpenAPI `3.0.3` · 5 operações em 1 paths · atualizado na origem em `2026-12-29T14:57:20.995Z`.
> Autenticação: header `X-API-Key`.

**OpenAPI completo (fonte da verdade):** [`openapi.json`](./openapi.json)

## Hosts & Sites

The read-only inventory: the consoles (hosts) in the organization, the sites configured on them, and the devices adopted at those sites.

This is the starting point for most integrations - other endpoints address targets by the host and site IDs returned here. Devices can be filtered to a single host or listed across the organization.

## ISP Metrics

WAN performance and uptime measurements for the organization's internet connections, aggregated into 5-minute or 1-hour buckets.

Two shapes for the same data: a GET for a single metric type over a time range, and a POST query for pulling several sites or longer windows in one call. The POST is a read - it uses a request body only because the selection can be large. Results are paginated.

## SD-WAN Configs

Site-to-site connectivity between the organization's networks: SD-WAN hub & spoke topologies and S2S-VPN meshes.

A configuration names the participating hosts, sites and networks, and is deployed as one unit. The `type` field selects the fabric (`sdwan-hbsp` or `s2s-vpn`) and is fixed once created. Deployment is asynchronous, so read the status endpoint for per-hub and per-spoke progress rather than inferring success from the write response.

## Índice de endpoints

| Categoria | Método | Path | Operação |
|---|---|---|---|
| cloud-connector | `GET` | `/v1/connector/consoles/{id}/*path` | Connector - GET |
| cloud-connector | `POST` | `/v1/connector/consoles/{id}/*path` | Connector - POST |
| cloud-connector | `PUT` | `/v1/connector/consoles/{id}/*path` | Connector - PUT |
| cloud-connector | `DELETE` | `/v1/connector/consoles/{id}/*path` | Connector - DELETE |
| cloud-connector | `PATCH` | `/v1/connector/consoles/{id}/*path` | Connector - PATCH |


---

## cloud-connector

Forward a request through the cloud to a UniFi application running on a specific console, using that application's own API.

One passthrough route per HTTP method: the path after the console ID is sent on to the console unchanged, and the application's response is returned as-is. Use it to reach Network, Protect and the other per-console APIs without a direct connection to the site.

Access is granted per console and per application, and the same grant covers reads and writes - there is no read-only mode for this surface. Each console is rate-limited independently, requests must finish within 25 seconds, and response bodies are capped.


### Connector - GET

`GET https://api.ui.com/v1/connector/consoles/{id}/*path`  ·  operationId: `ConnectorGet`

Forward GET requests to UniFi applications using RESTful HTTP methods. 

**Request Flow**: The request is proxied through `api.ui.com` cloud endpoint to the remote console at `http://127.0.0.1/proxy/[path]` with GET method. 

**Requirements**: 
- Console firmware version must >= 5.0.3
- For non-organization API keys: Limited to API key owner's consoles only (cannot access other admins' consoles)
- For organization API keys: Can access any console within the organization

**Rate Limit**: 
- Each console is limited to 100 requests per minute

**Limits**: 
- Request timeout: each proxied request must complete within 25 seconds; otherwise it is terminated and a timeout error is returned
- Response body size: the upstream response body is limited to 10 MB; larger responses are not supported

**API Documentation**: 
- Network API: [https://developer.ui.com/network](https://developer.ui.com/network)
- Protect API: [https://developer.ui.com/protect](https://developer.ui.com/protect)
- InnerSpace API: [https://developer.ui.com/innerspace](https://developer.ui.com/innerspace)

**Examples**: 
- Network: `GET /v1/connector/consoles/{id}/network/integration/v1/sites` retrieves network sites
- Protect: `GET /v1/connector/consoles/{id}/protect/integration/v1/meta/info` retrieves protect application info

**Response**: On success, the upstream API response is passed through directly. On error, a standardized error schema is returned.

**Parâmetros**

| Parâmetro | Em | Obrig. | Tipo | Descrição |
|---|---|---|---|---|
| `id` | path | sim | string | Host ID to proxy the request to |
| `path` | path | sim | string | API path to proxy |

**Resposta 200** - 200

_(estrutura vazia)_

**Erros possíveis:** `400`, `401`, `403`, `408`, `429`, `500`, `502`

<details><summary>Exemplo cURL</summary>

```bash
# Cloud
curl -X GET "https://api.ui.com/v1/connector/consoles/{id}/*path" \
     -H "X-API-Key: $UNIFI_SM_KEY"
```
</details>


### Connector - POST

`POST https://api.ui.com/v1/connector/consoles/{id}/*path`  ·  operationId: `ConnectorPost`

Forward POST requests to UniFi applications using RESTful HTTP methods. 

**Request Flow**: The request is proxied through `api.ui.com` cloud endpoint to the remote console at `http://127.0.0.1/proxy/[path]` with POST method. 

**Requirements**: 
- Console firmware version must >= 5.0.3
- For non-organization API keys: Limited to API key owner's consoles only (cannot access other admins' consoles)
- For organization API keys: Can access any console within the organization

**Rate Limit**: 
- Each console is limited to 100 requests per minute

**Limits**: 
- Request timeout: each proxied request must complete within 25 seconds; otherwise it is terminated and a timeout error is returned
- Response body size: the upstream response body is limited to 10 MB; larger responses are not supported

**API Documentation**: 
- Network API: [https://developer.ui.com/network](https://developer.ui.com/network)
- Protect API: [https://developer.ui.com/protect](https://developer.ui.com/protect)
- InnerSpace API: [https://developer.ui.com/innerspace](https://developer.ui.com/innerspace)

**Response**: On success, the upstream API response is passed through directly. On error, a standardized error schema is returned.

**Parâmetros**

| Parâmetro | Em | Obrig. | Tipo | Descrição |
|---|---|---|---|---|
| `id` | path | sim | string | Host ID to proxy the request to |
| `path` | path | sim | string | API path to proxy |

**Corpo da requisição** (`application/json`)

_(estrutura vazia)_

**Resposta 200** - 200

_(estrutura vazia)_

**Erros possíveis:** `400`, `401`, `403`, `408`, `429`, `500`, `502`

<details><summary>Exemplo cURL</summary>

```bash
# Cloud
curl -X POST "https://api.ui.com/v1/connector/consoles/{id}/*path" \
     -H "X-API-Key: $UNIFI_SM_KEY" \
     -H "Content-Type: application/json" -d '{ ... }'
```
</details>


### Connector - PUT

`PUT https://api.ui.com/v1/connector/consoles/{id}/*path`  ·  operationId: `ConnectorPut`

Forward PUT requests to UniFi applications using RESTful HTTP methods. 

**Request Flow**: The request is proxied through `api.ui.com` cloud endpoint to the remote console at `http://127.0.0.1/proxy/[path]` with PUT method. 

**Requirements**: 
- Console firmware version must >= 5.0.3
- For non-organization API keys: Limited to API key owner's consoles only (cannot access other admins' consoles)
- For organization API keys: Can access any console within the organization

**Rate Limit**: 
- Each console is limited to 100 requests per minute

**Limits**: 
- Request timeout: each proxied request must complete within 25 seconds; otherwise it is terminated and a timeout error is returned
- Response body size: the upstream response body is limited to 10 MB; larger responses are not supported

**API Documentation**: 
- Network API: [https://developer.ui.com/network](https://developer.ui.com/network)
- Protect API: [https://developer.ui.com/protect](https://developer.ui.com/protect)
- InnerSpace API: [https://developer.ui.com/innerspace](https://developer.ui.com/innerspace)

**Response**: On success, the upstream API response is passed through directly. On error, a standardized error schema is returned.

**Parâmetros**

| Parâmetro | Em | Obrig. | Tipo | Descrição |
|---|---|---|---|---|
| `id` | path | sim | string | Host ID to proxy the request to |
| `path` | path | sim | string | API path to proxy |

**Corpo da requisição** (`application/json`)

_(estrutura vazia)_

**Resposta 200** - 200

_(estrutura vazia)_

**Erros possíveis:** `400`, `401`, `403`, `408`, `429`, `500`, `502`

<details><summary>Exemplo cURL</summary>

```bash
# Cloud
curl -X PUT "https://api.ui.com/v1/connector/consoles/{id}/*path" \
     -H "X-API-Key: $UNIFI_SM_KEY" \
     -H "Content-Type: application/json" -d '{ ... }'
```
</details>


### Connector - DELETE

`DELETE https://api.ui.com/v1/connector/consoles/{id}/*path`  ·  operationId: `ConnectorDelete`

Forward DELETE requests to UniFi applications using RESTful HTTP methods. 

**Request Flow**: The request is proxied through `api.ui.com` cloud endpoint to the remote console at `http://127.0.0.1/proxy/[path]` with DELETE method. 

**Requirements**: 
- Console firmware version must >= 5.0.3
- For non-organization API keys: Limited to API key owner's consoles only (cannot access other admins' consoles)
- For organization API keys: Can access any console within the organization

**Rate Limit**: 
- Each console is limited to 100 requests per minute

**Limits**: 
- Request timeout: each proxied request must complete within 25 seconds; otherwise it is terminated and a timeout error is returned
- Response body size: the upstream response body is limited to 10 MB; larger responses are not supported

**API Documentation**: 
- Network API: [https://developer.ui.com/network](https://developer.ui.com/network)
- Protect API: [https://developer.ui.com/protect](https://developer.ui.com/protect)
- InnerSpace API: [https://developer.ui.com/innerspace](https://developer.ui.com/innerspace)

**Response**: On success, the upstream API response is passed through directly. On error, a standardized error schema is returned.

**Parâmetros**

| Parâmetro | Em | Obrig. | Tipo | Descrição |
|---|---|---|---|---|
| `id` | path | sim | string | Host ID to proxy the request to |
| `path` | path | sim | string | API path to proxy |

**Resposta 200** - 200

_(estrutura vazia)_

**Erros possíveis:** `400`, `401`, `403`, `408`, `429`, `500`, `502`

<details><summary>Exemplo cURL</summary>

```bash
# Cloud
curl -X DELETE "https://api.ui.com/v1/connector/consoles/{id}/*path" \
     -H "X-API-Key: $UNIFI_SM_KEY"
```
</details>


### Connector - PATCH

`PATCH https://api.ui.com/v1/connector/consoles/{id}/*path`  ·  operationId: `ConnectorPatch`

Forward PATCH requests to UniFi applications using RESTful HTTP methods. 

**Request Flow**: The request is proxied through `api.ui.com` cloud endpoint to the remote console at `http://127.0.0.1/proxy/[path]` with PATCH method. 

**Requirements**: 
- Console firmware version must >= 5.0.3
- For non-organization API keys: Limited to API key owner's consoles only (cannot access other admins' consoles)
- For organization API keys: Can access any console within the organization

**Rate Limit**: 
- Each console is limited to 100 requests per minute

**Limits**: 
- Request timeout: each proxied request must complete within 25 seconds; otherwise it is terminated and a timeout error is returned
- Response body size: the upstream response body is limited to 10 MB; larger responses are not supported

**API Documentation**: 
- Network API: [https://developer.ui.com/network](https://developer.ui.com/network)
- Protect API: [https://developer.ui.com/protect](https://developer.ui.com/protect)
- InnerSpace API: [https://developer.ui.com/innerspace](https://developer.ui.com/innerspace)

**Response**: On success, the upstream API response is passed through directly. On error, a standardized error schema is returned.

**Parâmetros**

| Parâmetro | Em | Obrig. | Tipo | Descrição |
|---|---|---|---|---|
| `id` | path | sim | string | Host ID to proxy the request to |
| `path` | path | sim | string | API path to proxy |

**Corpo da requisição** (`application/json`)

_(estrutura vazia)_

**Resposta 200** - 200

_(estrutura vazia)_

**Erros possíveis:** `400`, `401`, `403`, `408`, `429`, `500`, `502`

<details><summary>Exemplo cURL</summary>

```bash
# Cloud
curl -X PATCH "https://api.ui.com/v1/connector/consoles/{id}/*path" \
     -H "X-API-Key: $UNIFI_SM_KEY" \
     -H "Content-Type: application/json" -d '{ ... }'
```
</details>
