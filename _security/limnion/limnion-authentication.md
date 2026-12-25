---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Limnion Authentication
name_suffix: Authentication
oauth_flows: []
overview: Limnion declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Limnion
provider_slug: limnion
scheme_count: 1
schemes:
- header: Authorization
  in: header
  name: bearer
  note: '/readyz, /metrics and other operational paths are open; with tokens some (e.g. /metrics series naming workspaces) are for a token with "ask": ["*"].'
  optional: true
  permissions:
  - send
  - ask
  scheme: bearer
  type: http
slug: limnion-authentication
source_filename: limnion-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://github.com/siglake/siglake/blob/main/docs/sql-endpoint.md\ndocs: https://github.com/siglake/siglake/blob/main/docs/running.md\nsummary: >-\n  Optional bearer tokens per workspace. A reader or ingest server started with --tokens (a tokens.json file) requires\n  'Authorization: Bearer <token>'; without --tokens no authentication is required. Each token entry names the workspaces it\n  may send to (\"send\") and ask of (\"ask\"), may be stored as a sha256, and \"*\" grants every workspace. 401 carries\n  WWW-Authenticate Bearer. No OAuth, OIDC or API-key schemes are documented.\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  optional: true\n  permissions: [send, ask]\n  note: '/readyz, /metrics and other operational paths are open; with tokens some (e.g. /metrics series naming workspaces) are\n    for a token with \"ask\": [\"*\"].'\n"
source_yaml_url: https://artifacts.apis.io/limnion/authentication/limnion-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Observability
- OpenTelemetry
- Telemetry
- Logs
- Traces
- Metrics
- AI Agents
- Open Source
- Object Storage
- Iceberg
---
