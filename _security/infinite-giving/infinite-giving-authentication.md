---
anonymous_access: false
api_key_in: []
api_specs:
- filename: infinite-giving-campaign-designations-api-openapi.yml
  format: yaml
  label: Infinite Giving Campaign Designations API
  slug: infinite-giving-campaign-designations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinite-giving/openapi/infinite-giving-campaign-designations-api-openapi.yml
- filename: infinite-giving-campaigns-api-openapi.yml
  format: yaml
  label: Infinite Giving Campaigns API
  slug: infinite-giving-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinite-giving/openapi/infinite-giving-campaigns-api-openapi.yml
- filename: infinite-giving-donations-api-openapi.yml
  format: yaml
  label: Infinite Giving Donations API
  slug: infinite-giving-donations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinite-giving/openapi/infinite-giving-donations-api-openapi.yml
- filename: infinite-giving-organizations-api-openapi.yml
  format: yaml
  label: Infinite Giving Organizations API
  slug: infinite-giving-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinite-giving/openapi/infinite-giving-organizations-api-openapi.yml
- filename: infinite-giving-users-api-openapi.yml
  format: yaml
  label: Infinite Giving Users API
  slug: infinite-giving-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinite-giving/openapi/infinite-giving-users-api-openapi.yml
auth_types: []
description: Authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Infinite Giving Authentication
name_suffix: Authentication
oauth_flows: []
overview: Infinite Giving declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Infinite Giving
provider_slug: infinite-giving
scheme_count: 1
schemes:
- authorize_url: https://auth.infinitegiving.com/oauth2/authorize
  evidence: Infinite Giving uses the OAuth2 authorization code flow for API authentication.
  flows:
  - authorization_code
  how_to_obtain: You can request credentials from our team.
  name: OAuth2
  type: oauth2
slug: infinite-giving-authentication
source_filename: infinite-giving-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.infinitegiving.com/guide/getting-started/authentication/index.md
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.infinitegiving.com/guide/getting-started/authentication/index.md\nsources:\n- https://docs.infinitegiving.com/guide/getting-started/authentication/index.md\n- https://docs.infinitegiving.com/guide/getting-started/authentication\n- https://docs.infinitegiving.com/guide/getting-started/overview/index.md\n- https://docs.infinitegiving.com/guide/organization-management/onboarding/index.md\ndescription: Authentication\nschemes:\n- type: oauth2\n  name: OAuth2\n  evidence: Infinite Giving uses the OAuth2 authorization code flow for API authentication.\n  flows:\n  - authorization_code\n  authorize_url: https://auth.infinitegiving.com/oauth2/authorize\n  how_to_obtain: You can request credentials from our team.\nnote: Access tokens are sent in the Authorization header as a Bearer token.\ndocs: https://docs.infinitegiving.com/guide/getting-started/authentication/index.md\n"
source_yaml_url: https://artifacts.apis.io/infinite-giving/authentication/infinite-giving-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Non-Profit
- Fintech
- Donations
- Financial Management
---
