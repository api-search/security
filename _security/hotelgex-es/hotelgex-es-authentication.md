---
anonymous_access: true
api_key_in: []
api_specs:
- filename: hotelgex-es-openapi-generated.yml
  format: yaml
  label: HotelGEX REST API v1
  slug: hotelgex-rest-api-v1
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hotelgex-es/openapi/_ae-authored/hotelgex-es-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: HotelGEX Authentication
name_suffix: Authentication
oauth_flows: []
overview: HotelGEX declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: HotelGEX
provider_slug: hotelgex-es
scheme_count: 4
schemes:
- applies_to: REST API v1 (https://app.hotelgex.es/api/v1)
  description: 'Cada hotel tiene sus propias claves secretas ( hgxk_… ), con permisos por ámbito: setup:read , setup:write , bookings:read , bookings:write y ari:read . Las crea el equipo de HotelGEX y se muestran una sola vez. Las claves de pruebas ( hgxk_test_… ) solo abren el sandbox.'
  header: 'Authorization: Bearer hgxk_…'
  issued_by: HotelGEX team, per hotel, shown once
  key_prefixes:
    live: hgxk_
    test: hgxk_test_
  name: hotel-api-key
  scheme: bearer
  scopes:
  - setup:read
  - setup:write
  - bookings:read
  - bookings:write
  - ari:read
  type: http
- applies_to: Channex Open Channel (https://app.hotelgex.es/api/channex-oc/)
  description: Clave del hotel para Open Channel, en la cabecera api-key.
  header: api-key
  in: header
  name: channex-open-channel-key
  type: apiKey
- applies_to: HotelGEX panel MCP (https://app.hotelgex.es/mcp)
  dynamic_client_registration: https://app.hotelgex.es/mcp/oauth/register
  evidence:
  - https://app.hotelgex.es/.well-known/oauth-protected-resource
  - https://app.hotelgex.es/.well-known/oauth-authorization-server
  flows:
    authorizationCode:
      authorizationUrl: https://app.hotelgex.es/mcp/oauth/authorize
      pkce: S256
      scopes:
        hgx.read: read access to the hotel panel
      tokenUrl: https://app.hotelgex.es/mcp/oauth/token
  name: panel-mcp-oauth
  token_endpoint_auth_methods:
  - none
  type: oauth2
- applies_to: Docs MCP (https://app.hotelgex.es/mcp/docs) and guest MCP (https://app.hotelgex.es/mcp/hoteles)
  description: Documentación MCP Abierta a todos, sin cuenta
  name: open-mcp
  type: none
slug: hotelgex-es-authentication
source_filename: hotelgex-es-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: HotelGEX authentication\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://hotelgex.es/desarrolladores/\ndocs: https://hotelgex.es/desarrolladores/#auth\nschemes:\n- name: hotel-api-key\n  type: http\n  scheme: bearer\n  applies_to: REST API v1 (https://app.hotelgex.es/api/v1)\n  header: 'Authorization: Bearer hgxk_…'\n  description: 'Cada hotel tiene sus propias claves secretas ( hgxk_… ), con permisos por ámbito: setup:read , setup:write\n    , bookings:read , bookings:write y ari:read . Las crea el equipo de HotelGEX y se muestran una sola vez. Las claves de\n    pruebas ( hgxk_test_… ) solo abren el sandbox.'\n  key_prefixes:\n    live: hgxk_\n    test: hgxk_test_\n  issued_by: HotelGEX team, per hotel, shown once\n  scopes:\n  - setup:read\n  - setup:write\n  - bookings:read\n  - bookings:write\n  - ari:read\n- name: channex-open-channel-key\n  type: apiKey\n  in: header\n  header: api-key\n  applies_to: Channex Open Channel (https://app.hotelgex.es/api/channex-oc/)\n\
  \  description: Clave del hotel para Open Channel, en la cabecera api-key.\n- name: panel-mcp-oauth\n  type: oauth2\n  applies_to: HotelGEX panel MCP (https://app.hotelgex.es/mcp)\n  flows:\n    authorizationCode:\n      authorizationUrl: https://app.hotelgex.es/mcp/oauth/authorize\n      tokenUrl: https://app.hotelgex.es/mcp/oauth/token\n      pkce: S256\n      scopes:\n        hgx.read: read access to the hotel panel\n  dynamic_client_registration: https://app.hotelgex.es/mcp/oauth/register\n  token_endpoint_auth_methods:\n  - none\n  evidence:\n  - https://app.hotelgex.es/.well-known/oauth-protected-resource\n  - https://app.hotelgex.es/.well-known/oauth-authorization-server\n- name: open-mcp\n  type: none\n  applies_to: Docs MCP (https://app.hotelgex.es/mcp/docs) and guest MCP (https://app.hotelgex.es/mcp/hoteles)\n  description: Documentación MCP Abierta a todos, sin cuenta\n"
source_yaml_url: https://artifacts.apis.io/hotelgex-es/authentication/hotelgex-es-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Hotels
- Hospitality
- Booking Engine
- Property Management
- Channel Manager
- A2A
- MCP
- Travel
---
