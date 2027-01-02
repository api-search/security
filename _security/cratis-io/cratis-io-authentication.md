---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Cratis Authentication
name_suffix: Authentication
oauth_flows: []
overview: Cratis declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Cratis
provider_slug: cratis-io
scheme_count: 3
schemes:
- description: Client ID and client secret identify an application; the client attaches a bearer token to every gRPC call and refreshes it ahead of expiry.
  flow: clientCredentials
  tokenUrl: /connect/token (on the self-hosted Chronicle server)
  type: oauth2
- description: An API key as an alternative to client credentials (Cratis__Chronicle__Mcp__ApiKey).
  type: apiKey
- description: cratis chronicle login <user> stores a token bound to the TLS endpoint that issued it.
  type: user-login
slug: cratis-io-authentication
source_filename: cratis-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://www.cratis.io/chronicle-mcp/configuration/\n- https://www.cratis.io/cli/chronicle/auth/\ndocs: https://www.cratis.io/cli/chronicle/auth/\nschemes:\n- type: oauth2\n  flow: clientCredentials\n  tokenUrl: /connect/token (on the self-hosted Chronicle server)\n  description: Client ID and client secret identify an application; the client attaches a bearer token to every gRPC call and refreshes it ahead of expiry.\n- type: apiKey\n  description: An API key as an alternative to client credentials (Cratis__Chronicle__Mcp__ApiKey).\n- type: user-login\n  description: cratis chronicle login <user> stores a token bound to the TLS endpoint that issued it.\ndevelopment_credentials: Well-known development credentials exist for local use and must be explicitly enabled.\n"
source_yaml_url: https://artifacts.apis.io/cratis-io/authentication/cratis-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Event Sourcing
- CQRS
- Event Store
- gRPC
- MCP
- Open Source
- Developer Tools
- .NET
---
