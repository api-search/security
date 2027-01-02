---
anonymous_access: false
api_key_in: []
api_specs:
- filename: outseta-activity-api-openapi.yml
  format: yaml
  label: Outseta Activity API
  slug: outseta-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outseta/openapi/outseta-activity-api-openapi.yml
- filename: outseta-attribute-api-openapi.yml
  format: yaml
  label: Outseta Attribute API
  slug: outseta-attribute-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outseta/openapi/outseta-attribute-api-openapi.yml
- filename: outseta-billing-v2-api-openapi.yml
  format: yaml
  label: Outseta Billing (v2) API
  slug: outseta-billing-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outseta/openapi/outseta-billing-v2-api-openapi.yml
- filename: outseta-billing-v3-api-openapi.yml
  format: yaml
  label: Outseta Billing (v3) API
  slug: outseta-billing-v3-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outseta/openapi/outseta-billing-v3-api-openapi.yml
- filename: outseta-crm-api-openapi.yml
  format: yaml
  label: Outseta CRM API
  slug: outseta-crm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outseta/openapi/outseta-crm-api-openapi.yml
- filename: outseta-email-api-openapi.yml
  format: yaml
  label: Outseta Email API
  slug: outseta-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outseta/openapi/outseta-email-api-openapi.yml
- filename: outseta-public-api-openapi.yml
  format: yaml
  label: Outseta Public API
  slug: outseta-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outseta/openapi/outseta-public-api-openapi.yml
- filename: outseta-support-api-openapi.yml
  format: yaml
  label: Outseta Support API
  slug: outseta-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outseta/openapi/outseta-support-api-openapi.yml
- filename: outseta-template-api-openapi.yml
  format: yaml
  label: Outseta Template API
  slug: outseta-template-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outseta/openapi/outseta-template-api-openapi.yml
auth_types: []
description: Authentication schemes for Outseta API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Outseta Authentication
name_suffix: Authentication
oauth_flows: []
overview: Outseta declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Outseta
provider_slug: outseta
scheme_count: 2
schemes:
- evidence: Use API keys when calling the API from a backend you control. Each key has a paired secret — together they're sent in the `Authorization` header.
  header: Authorization
  how_to_obtain: Generate keys from the Outseta admin console under Settings → API Keys.
  location: header
  name: API key (server-to-server)
  type: apiKey
- evidence: For client-side calls (e.g. a logged-in user fetching their own data), use a JWT access token issued by the Outseta auth flow.
  header: Authorization
  how_to_obtain: JWT access token issued by the Outseta auth flow.
  location: header
  name: Bearer token (client-side)
  type: http-bearer
slug: outseta-authentication
source_filename: outseta-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.outseta.com/essentials/authentication.md
source_yaml: "generated: '2026-12-18'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.outseta.com/essentials/authentication.md\nsources:\n- https://docs.outseta.com/essentials/authentication.md\n- https://docs.outseta.com/api-reference/public/complete-login-when-user-has-two-factor-authentication-enabled.md\n- https://docs.outseta.com/api-reference/public/exchange-a-magic-link-token-for-an-access-token-passwordless-login.md\ndescription: Authentication schemes for Outseta API\nschemes:\n- type: apiKey\n  name: API key (server-to-server)\n  evidence: Use API keys when calling the API from a backend you control. Each key has a paired secret — together they're sent in the `Authorization`\n    header.\n  location: header\n  header: Authorization\n  how_to_obtain: Generate keys from the Outseta admin console under Settings → API Keys.\n- type: http-bearer\n  name: Bearer token (client-side)\n  evidence: For client-side calls (e.g. a logged-in user fetching\
  \ their own data), use a JWT access token issued by the Outseta auth flow.\n  location: header\n  header: Authorization\n  how_to_obtain: JWT access token issued by the Outseta auth flow.\nnote: Outseta does not document OAuth2 flows, token URLs, or scopes on the referenced pages.\ndocs: https://docs.outseta.com/essentials/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/outseta/authentication/outseta-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Membership
- Software-as-a-Service
- Billing
- CRM
---
