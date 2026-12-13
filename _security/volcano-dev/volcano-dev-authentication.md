---
anonymous_access: false
api_key_in: []
api_specs:
- filename: volcano-dev-openapi.yml
  format: yaml
  label: Volcano API
  slug: volcano-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/volcano-dev/openapi/volcano-dev-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 5
method: derived
name: Volcano Authentication
name_suffix: Authentication
oauth_flows: []
overview: Volcano declares 5 security scheme(s) across its OpenAPI definitions.
provider_name: Volcano
provider_slug: volcano-dev
scheme_count: 5
schemes:
- bearerFormat: JWT
  description: Project-specific public key for frontend authentication.
  name: AnonKey
  scheme: bearer
  type: http
- bearerFormat: JWT
  description: Auth user access token obtained from signup/signin.
  name: AuthUserAccessToken
  scheme: bearer
  type: http
- bearerFormat: opaque
  description: Project access token, scoped to a single project. Starts with `pt-`.
  name: ProjectAccessToken
  scheme: bearer
  type: http
- bearerFormat: JWT
  description: Service role key for admin operations.
  name: ServiceRoleKey
  scheme: bearer
  type: http
- bearerFormat: opaque
  description: Platform token, which acts on every project in your account.
  name: UserToken
  scheme: bearer
  type: http
slug: volcano-dev-authentication
source_filename: volcano-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: derived\nsource: openapi/volcano-dev-openapi.yml\ndocs: https://docs.volcano.dev/docs/platform/api-reference/authentication.md\nschemes:\n- name: AnonKey\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: Project-specific public key for frontend authentication.\n- name: AuthUserAccessToken\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: Auth user access token obtained from signup/signin.\n- name: ProjectAccessToken\n  type: http\n  scheme: bearer\n  bearerFormat: opaque\n  description: Project access token, scoped to a single project. Starts with `pt-`.\n- name: ServiceRoleKey\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: Service role key for admin operations.\n- name: UserToken\n  type: http\n  scheme: bearer\n  bearerFormat: opaque\n  description: Platform token, which acts on every project in your account.\n"
source_yaml_url: https://artifacts.apis.io/volcano-dev/authentication/volcano-dev-authentication.yml
summary_line: 5 schemes
tags:
- Company
- Hosting
- Serverless
- Functions
- Database
- PostgreSQL
- Authentication
- Real-Time
- Storage
- Sandbox
- AI Agents
- Developer Tools
---
