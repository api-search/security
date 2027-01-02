---
anonymous_access: false
api_key_in: []
api_specs:
- filename: phoenixml-dev-openapi-generated.yml
  format: yaml
  label: PhoenixmlDb API
  slug: phoenixml-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phoenixml-dev/openapi/_ae-authored/phoenixml-dev-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: PhoenixmlDb Authentication
name_suffix: Authentication
oauth_flows: []
overview: PhoenixmlDb declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: PhoenixmlDb
provider_slug: phoenixml-dev
scheme_count: 3
schemes:
- description: Every REST endpoint requires an API key in the X-Api-Key header (header name configurable via Auth:ApiKey:HeaderName, must not be Authorization) or a JWT. Unknown, disabled or expired key gets 401. Keys outside Development must be at least 32 characters; the docs show a phx_ prefix generated with openssl.
  header: X-Api-Key
  in: header
  name: apiKey
  source: openapi
  type: apiKey
- bearerFormat: JWT
  description: REST server also accepts a JWT in Authorization Bearer when Auth:Jwt:Enabled is true (symmetric SecretKey of at least 32 bytes; Issuer required). Auth:Jwt:Authority (OpenID Connect) is not supported yet and fails startup.
  name: jwtBearer
  scheme: bearer
  source: docs
  type: http
- description: The gRPC server expects authorization Bearer <key> metadata, supplied as call credentials over TLS.
  name: grpcBearer
  scheme: bearer
  source: docs
  type: http
slug: phoenixml-dev-authentication
source_filename: phoenixml-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://phoenixml.dev/phoenixmldb/deployment/server-mode\ndocs: https://phoenixml.dev/phoenixmldb/deployment/server-mode\nnote: Self-hosted server; the operator issues and stores keys (as SHA-256 hashes) in configuration. No vendor-hosted auth service.\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  header: X-Api-Key\n  description: Every REST endpoint requires an API key in the X-Api-Key header (header name configurable via Auth:ApiKey:HeaderName, must not be Authorization) or a JWT. Unknown, disabled or expired key gets 401. Keys outside Development must be at least 32 characters; the docs show a phx_ prefix generated with openssl.\n  source: openapi\n- name: jwtBearer\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: REST server also accepts a JWT in Authorization Bearer when Auth:Jwt:Enabled is true (symmetric SecretKey of at least 32 bytes; Issuer required). Auth:Jwt:Authority (OpenID Connect)\
  \ is not supported yet and fails startup.\n  source: docs\n- name: grpcBearer\n  type: http\n  scheme: bearer\n  description: The gRPC server expects authorization Bearer <key> metadata, supplied as call credentials over TLS.\n  source: docs\npermissions:\n  model: Each key's Permission (or a JWT permission claim) is read, write, admin or full; full equals admin and each level includes the ones below. Insufficient level gets 403.\n  levels: [read, write, admin, full]\nopen_routes: [/health, /health/live, /health/ready]\nkey_rotation: Add an entry with the same Name and a new Id and key, move callers, then remove the old entry; Expires retires a key on schedule.\n"
source_yaml_url: https://artifacts.apis.io/phoenixml-dev/authentication/phoenixml-dev-authentication.yml
summary_line: 3 schemes
tags:
- Company
- XML
- XQuery
- XSLT
- Database
- .NET
- MCP
- Document Database
---
