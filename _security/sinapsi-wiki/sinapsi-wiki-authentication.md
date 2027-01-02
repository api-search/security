---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sinapsi-wiki-account-api-openapi.yml
  format: yaml
  label: Sinapsi.wiki Account API
  slug: sinapsi-wiki-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinapsi-wiki/openapi/sinapsi-wiki-account-api-openapi.yml
- filename: sinapsi-wiki-allegati-api-openapi.yml
  format: yaml
  label: Sinapsi.wiki Allegati API
  slug: sinapsi-wiki-allegati-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinapsi-wiki/openapi/sinapsi-wiki-allegati-api-openapi.yml
- filename: sinapsi-wiki-auth-api-openapi.yml
  format: yaml
  label: Sinapsi.wiki Auth API
  slug: sinapsi-wiki-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinapsi-wiki/openapi/sinapsi-wiki-auth-api-openapi.yml
- filename: sinapsi-wiki-billing-api-openapi.yml
  format: yaml
  label: Sinapsi.wiki Billing API
  slug: sinapsi-wiki-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinapsi-wiki/openapi/sinapsi-wiki-billing-api-openapi.yml
- filename: sinapsi-wiki-invites-api-openapi.yml
  format: yaml
  label: Sinapsi.wiki Invites API
  slug: sinapsi-wiki-invites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinapsi-wiki/openapi/sinapsi-wiki-invites-api-openapi.yml
- filename: sinapsi-wiki-oauth-api-openapi.yml
  format: yaml
  label: Sinapsi.wiki OAuth API
  slug: sinapsi-wiki-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinapsi-wiki/openapi/sinapsi-wiki-oauth-api-openapi.yml
- filename: sinapsi-wiki-opzioni-api-openapi.yml
  format: yaml
  label: Sinapsi.wiki Opzioni API
  slug: sinapsi-wiki-opzioni-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinapsi-wiki/openapi/sinapsi-wiki-opzioni-api-openapi.yml
- filename: sinapsi-wiki-paid-api-openapi.yml
  format: yaml
  label: Sinapsi.wiki Paid API
  slug: sinapsi-wiki-paid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinapsi-wiki/openapi/sinapsi-wiki-paid-api-openapi.yml
- filename: sinapsi-wiki-public-api-openapi.yml
  format: yaml
  label: Sinapsi.wiki Public API
  slug: sinapsi-wiki-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinapsi-wiki/openapi/sinapsi-wiki-public-api-openapi.yml
- filename: sinapsi-wiki-spaces-api-openapi.yml
  format: yaml
  label: Sinapsi.wiki Spaces API
  slug: sinapsi-wiki-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinapsi-wiki/openapi/sinapsi-wiki-spaces-api-openapi.yml
- filename: sinapsi-wiki-verifica-api-openapi.yml
  format: yaml
  label: Sinapsi.wiki Verifica API
  slug: sinapsi-wiki-verifica-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinapsi-wiki/openapi/sinapsi-wiki-verifica-api-openapi.yml
- filename: sinapsi-wiki-well-known-api-openapi.yml
  format: yaml
  label: Sinapsi.wiki .well Known API
  slug: sinapsi-wiki-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinapsi-wiki/openapi/sinapsi-wiki-well-known-api-openapi.yml
auth_types: []
description: Sinapsi.wiki uses account tokens, space tokens, and OAuth sign‑in for authentication.
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Sinapsi.wiki Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sinapsi.wiki declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Sinapsi.wiki
provider_slug: sinapsi-wiki
scheme_count: 3
schemes:
- evidence: account token, space token, or OAuth sign-in
  header: Authorization
  location: header
  name: account token
  type: http-bearer
- evidence: account token, space token, or OAuth sign-in
  header: Authorization
  location: header
  name: space token
  type: http-bearer
- evidence: account token, space token, or OAuth sign-in
  name: OAuth sign‑in
  type: oauth2
slug: sinapsi-wiki-authentication
source_filename: sinapsi-wiki-authentication.yml
source_heading: Authentication Profile
source_url: https://sinapsi.wiki/docs/authentication-and-limits.md
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://sinapsi.wiki/docs/authentication-and-limits.md\nsources:\n- https://sinapsi.wiki/docs/authentication-and-limits.md\n- https://sinapsi.wiki/docs/authentication-and-limits/\n- https://sinapsi.wiki/docs/quickstart.md\n- https://sinapsi.wiki/docs/quickstart/\ndescription: Sinapsi.wiki uses account tokens, space tokens, and OAuth sign‑in for authentication.\nschemes:\n- type: http-bearer\n  name: account token\n  evidence: account token, space token, or OAuth sign-in\n  location: header\n  header: Authorization\n- type: http-bearer\n  name: space token\n  evidence: account token, space token, or OAuth sign-in\n  location: header\n  header: Authorization\n- type: oauth2\n  name: OAuth sign‑in\n  evidence: account token, space token, or OAuth sign-in\ndocs: https://sinapsi.wiki/docs/authentication-and-limits.md\n"
source_yaml_url: https://artifacts.apis.io/sinapsi-wiki/authentication/sinapsi-wiki-authentication.yml
summary_line: 3 schemes
tags:
- Company
- AI Agents
- Agent Memory
- MCP
- Knowledge Base
- Wiki
- Collaboration
- REST API
---
