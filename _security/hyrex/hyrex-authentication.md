---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Hyrex Authentication
name_suffix: Authentication
oauth_flows: []
overview: Hyrex declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Hyrex
provider_slug: hyrex
scheme_count: 2
schemes:
- applies_to: Hyrex Cloud GatewayService (gRPC)
  description: The Python SDK's PerformanceDispatcher sends the Hyrex Cloud API key as gRPC metadata (("x-api-key", api_key)) on every GatewayService call, over a TLS secure_channel by default (port 443, overridable with HYREX_PERFORMANCE_SERVER_HOST/PORT).
  env_var: HYREX_API_KEY
  header: x-api-key
  in: grpc-metadata
  name: x-api-key
  type: apiKey
- applies_to: self-hosted (open-source) mode
  description: In self-hosted mode the SDK talks directly to PostgreSQL; README states HYREX_DATABASE_URL (PostgreSQL connection string) is required. No HTTP/gRPC API authentication is involved.
  env_var: HYREX_DATABASE_URL
  name: postgres-connection-string
  type: connection-string
slug: hyrex-authentication
source_filename: hyrex-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://github.com/hyrex-labs/hyrex-python/blob/develop/hyrex/dispatcher/performance_dispatcher.py\ndocs: https://github.com/hyrex-labs/hyrex-python\nschemes:\n- name: x-api-key\n  type: apiKey\n  in: grpc-metadata\n  header: x-api-key\n  env_var: HYREX_API_KEY\n  applies_to: Hyrex Cloud GatewayService (gRPC)\n  description: The Python SDK's PerformanceDispatcher sends the Hyrex Cloud API key as gRPC metadata ((\"x-api-key\", api_key)) on every GatewayService call, over a TLS secure_channel by default (port 443, overridable with HYREX_PERFORMANCE_SERVER_HOST/PORT).\n- name: postgres-connection-string\n  type: connection-string\n  env_var: HYREX_DATABASE_URL\n  applies_to: self-hosted (open-source) mode\n  description: In self-hosted mode the SDK talks directly to PostgreSQL; README states HYREX_DATABASE_URL (PostgreSQL connection string) is required. No HTTP/gRPC API authentication is involved.\nnote: No hosted documentation\
  \ page on authentication could be read -- www.hyrex.io returns HTTP 402 (Vercel DEPLOYMENT_DISABLED) and docs.hyrex.io does not resolve. Values are read from the first-party SDK source and README on GitHub.\n"
source_yaml_url: https://artifacts.apis.io/hyrex/authentication/hyrex-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Task Orchestration
- Task Queue
- PostgreSQL
- Background Jobs
- Workflows
- Open Source
- Developer Tools
- Python
- TypeScript
---
