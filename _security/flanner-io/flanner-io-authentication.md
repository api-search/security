---
anonymous_access: false
api_key_in: []
api_specs:
- filename: flanner-io-audit-api-openapi.yml
  format: yaml
  label: Flanner Audit API
  slug: flanner-io-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flanner-io/openapi/flanner-io-audit-api-openapi.yml
- filename: flanner-io-auth-api-openapi.yml
  format: yaml
  label: Flanner Auth API
  slug: flanner-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flanner-io/openapi/flanner-io-auth-api-openapi.yml
- filename: flanner-io-billing-api-openapi.yml
  format: yaml
  label: Flanner Billing API
  slug: flanner-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flanner-io/openapi/flanner-io-billing-api-openapi.yml
- filename: flanner-io-devices-api-openapi.yml
  format: yaml
  label: Flanner Devices API
  slug: flanner-io-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flanner-io/openapi/flanner-io-devices-api-openapi.yml
- filename: flanner-io-entitlements-api-openapi.yml
  format: yaml
  label: Flanner Entitlements API
  slug: flanner-io-entitlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flanner-io/openapi/flanner-io-entitlements-api-openapi.yml
- filename: flanner-io-flanner-control-plane-api-openapi.yml
  format: yaml
  label: Flanner Flanner Control Plane API
  slug: flanner-io-flanner-control-plane-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flanner-io/openapi/flanner-io-flanner-control-plane-api-openapi.yml
- filename: flanner-io-health-api-openapi.yml
  format: yaml
  label: Flanner Health API
  slug: flanner-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flanner-io/openapi/flanner-io-health-api-openapi.yml
- filename: flanner-io-invitations-api-openapi.yml
  format: yaml
  label: Flanner Invitations API
  slug: flanner-io-invitations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flanner-io/openapi/flanner-io-invitations-api-openapi.yml
- filename: flanner-io-members-api-openapi.yml
  format: yaml
  label: Flanner Members API
  slug: flanner-io-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flanner-io/openapi/flanner-io-members-api-openapi.yml
- filename: flanner-io-privacy-api-openapi.yml
  format: yaml
  label: Flanner Privacy API
  slug: flanner-io-privacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flanner-io/openapi/flanner-io-privacy-api-openapi.yml
- filename: flanner-io-relay-api-openapi.yml
  format: yaml
  label: Flanner Relay API
  slug: flanner-io-relay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flanner-io/openapi/flanner-io-relay-api-openapi.yml
- filename: flanner-io-sign-in-api-openapi.yml
  format: yaml
  label: Flanner Sign In API
  slug: flanner-io-sign-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flanner-io/openapi/flanner-io-sign-in-api-openapi.yml
- filename: flanner-io-sign-out-api-openapi.yml
  format: yaml
  label: Flanner Sign Out API
  slug: flanner-io-sign-out-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flanner-io/openapi/flanner-io-sign-out-api-openapi.yml
- filename: flanner-io-workspaces-api-openapi.yml
  format: yaml
  label: Flanner Workspaces API
  slug: flanner-io-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flanner-io/openapi/flanner-io-workspaces-api-openapi.yml
- filename: flanner-io-signup-api-openapi.yml
  format: yaml
  label: Flanner Signup API
  slug: flanner-io-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flanner-io/openapi/flanner-io-signup-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Flanner Authentication
name_suffix: Authentication
oauth_flows: []
overview: Flanner declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Flanner
provider_slug: flanner-io
scheme_count: 2
schemes:
- description: You sign in with a mailed link; there are no passwords. Sign-in links expire after 30 minutes and are spent on first use.
  evidence: https://flanner.io/privacy
  name: magic-link
  type: other
- description: Machines authenticate with a key they hold; the control plane signs a day-long entitlement naming the workspaces a device may enter and its role, verified offline by devices.
  evidence: https://flanner.io/security
  name: device-key
  type: other
slug: flanner-io-authentication
source_filename: flanner-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Flanner authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://flanner.io/security\ndocs: https://flanner.io/security\nschemes:\n- name: magic-link\n  type: other\n  description: You sign in with a mailed link; there are no passwords. Sign-in links expire after 30 minutes and are spent\n    on first use.\n  evidence: https://flanner.io/privacy\n- name: device-key\n  type: other\n  description: Machines authenticate with a key they hold; the control plane signs a day-long entitlement naming the workspaces\n    a device may enter and its role, verified offline by devices.\n  evidence: https://flanner.io/security\nnote: The published OpenAPI declares no securitySchemes; the auth model above is from the provider docs. Endpoints were not\n  called.\n"
source_yaml_url: https://artifacts.apis.io/flanner-io/authentication/flanner-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- AI Agents
- MCP
- Developer Tools
- Command Line Interface
- Open Source
- Claude Code
- Codex
- Plan Management
---
