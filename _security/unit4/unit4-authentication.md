---
anonymous_access: false
api_key_in: []
api_specs:
- filename: unit4-openapi-generated.yml
  format: yaml
  label: Unit4 API
  slug: unit4-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unit4/openapi/_ae-authored/unit4-openapi-generated.yml
auth_types: []
description: Authentication & Security
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Unit4 Authentication
name_suffix: Authentication
oauth_flows: []
overview: Unit4 declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Unit4
provider_slug: unit4
scheme_count: 1
schemes:
- evidence: 'Most ERPx integrations use OAuth 2.0 to: Request an access token from an Identity Provider Send the token as a Bearer token in the Authorization header'
  how_to_obtain: Obtain client ID and secret from Unit4 during onboarding, then implement the Client Credentials Flow to request a token from the Identity Provider.
  name: OAuth 2.0
  type: oauth2
slug: unit4-authentication
source_filename: unit4-authentication.yml
source_heading: Authentication Profile
source_url: https://develop.unit4cloud.com/erpx/auth-security/
source_yaml: "generated: '2026-12-19'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://develop.unit4cloud.com/erpx/auth-security/\nsources:\n- https://develop.unit4cloud.com/erpx/auth-security/\n- https://develop.unit4cloud.com/erpx/getting-started/\n- https://develop.unit4cloud.com/erpx/reference/accounting/object__automatic_posting_setup/\n- https://develop.unit4cloud.com/erpx/reference/system-administration/event_setup/\ndescription: Authentication & Security\nschemes:\n- type: oauth2\n  name: OAuth 2.0\n  evidence: 'Most ERPx integrations use OAuth 2.0 to: Request an access token from an Identity Provider Send the token as a Bearer token in the\n    Authorization header'\n  how_to_obtain: Obtain client ID and secret from Unit4 during onboarding, then implement the Client Credentials Flow to request a token from\n    the Identity Provider.\ndocs: https://develop.unit4cloud.com/erpx/auth-security/\n"
source_yaml_url: https://artifacts.apis.io/unit4/authentication/unit4-authentication.yml
summary_line: 1 scheme
tags:
- ERP
- Cloud ERP
- Finance
- Human Resources
- Payroll
- Project Management
- Procurement
- Inventory
- Business Planning
- Peppol
- E-Invoicing
- Service Organizations
- Public Sector
---
