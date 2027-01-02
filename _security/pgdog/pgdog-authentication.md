---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 8
method: searched
name: PgDog Authentication
name_suffix: Authentication
oauth_flows: []
overview: PgDog declares 8 security scheme(s) across its OpenAPI definitions.
provider_name: PgDog
provider_slug: pgdog
scheme_count: 8
schemes:
- algorithms:
  - SCRAM-SHA-256
  - SCRAM-SHA-256-PLUS (not supported per docs table)
  - MD5
  - Plain
  docs: https://docs.pgdog.dev/features/auth/password/
  name: postgres-password
  note: Users configured in users.toml, or passthrough authentication (disabled by default) where PgDog uses the client-provided credentials against PostgreSQL.
  surface: PostgreSQL proxy (client and server connections)
  type: database-password
- docs: https://docs.pgdog.dev/features/auth/mtls/
  name: mtls
  surface: PostgreSQL proxy
  type: mutualTLS
- docs: https://docs.pgdog.dev/features/auth/rds-iam/
  name: rds-iam
  surface: server connections to Amazon RDS
  type: cloud-iam
- docs: https://docs.pgdog.dev/features/auth/azure-workload/
  name: azure-workload-identity
  surface: server connections to Azure
  type: cloud-iam
- docs: https://docs.pgdog.dev/features/auth/hashicorp-vault/
  name: hashicorp-vault
  surface: credential source
  type: secrets-backend
- docs: https://docs.pgdog.dev/enterprise_edition/mcp/
  name: mcp-bearer
  scheme: bearer
  surface: Enterprise MCP server (/mcp)
  type: http
- docs: https://docs.pgdog.dev/enterprise_edition/control_plane/installation/
  name: control-plane-oauth2
  providers:
  - GitHub
  - Google
  surface: Enterprise control plane web dashboard
  type: oauth2
- docs: https://docs.pgdog.dev/configuration/pgdog.toml/control/
  name: control-plane-token
  surface: PgDog instance -> control plane (pgdog.toml [control] endpoint + token)
  type: apiKey
slug: pgdog-authentication
source_filename: pgdog-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- https://docs.pgdog.dev/features/auth/\n- https://docs.pgdog.dev/features/auth/password/\n- https://docs.pgdog.dev/enterprise_edition/mcp/\n- https://docs.pgdog.dev/enterprise_edition/control_plane/installation/\ndocs: https://docs.pgdog.dev/features/auth/\nschemes:\n- name: postgres-password\n  type: database-password\n  surface: PostgreSQL proxy (client and server connections)\n  algorithms:\n  - SCRAM-SHA-256\n  - SCRAM-SHA-256-PLUS (not supported per docs table)\n  - MD5\n  - Plain\n  docs: https://docs.pgdog.dev/features/auth/password/\n  note: Users configured in users.toml, or passthrough authentication (disabled by default) where PgDog uses the\n    client-provided credentials against PostgreSQL.\n- name: mtls\n  type: mutualTLS\n  surface: PostgreSQL proxy\n  docs: https://docs.pgdog.dev/features/auth/mtls/\n- name: rds-iam\n  type: cloud-iam\n  surface: server connections to Amazon RDS\n  docs: https://docs.pgdog.dev/features/auth/rds-iam/\n\
  - name: azure-workload-identity\n  type: cloud-iam\n  surface: server connections to Azure\n  docs: https://docs.pgdog.dev/features/auth/azure-workload/\n- name: hashicorp-vault\n  type: secrets-backend\n  surface: credential source\n  docs: https://docs.pgdog.dev/features/auth/hashicorp-vault/\n- name: mcp-bearer\n  type: http\n  scheme: bearer\n  surface: Enterprise MCP server (/mcp)\n  docs: https://docs.pgdog.dev/enterprise_edition/mcp/\n- name: control-plane-oauth2\n  type: oauth2\n  providers:\n  - GitHub\n  - Google\n  surface: Enterprise control plane web dashboard\n  docs: https://docs.pgdog.dev/enterprise_edition/control_plane/installation/\n- name: control-plane-token\n  type: apiKey\n  surface: PgDog instance -> control plane (pgdog.toml [control] endpoint + token)\n  docs: https://docs.pgdog.dev/configuration/pgdog.toml/control/\n"
source_yaml_url: https://artifacts.apis.io/pgdog/authentication/pgdog-authentication.yml
summary_line: 8 schemes
tags:
- Database sharding
- PostgreSQL scaling
- Distributed Database
- ACID compliance
- Open Source
- Enterprise
- Connection Pooling
- Load Balancing
- PostgreSQL
- MCP
---
