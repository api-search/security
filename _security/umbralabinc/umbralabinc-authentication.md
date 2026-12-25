---
anonymous_access: false
api_key_in: []
api_specs:
- filename: umbralabinc-client-credentials-api-openapi.yml
  format: yaml
  label: Umbra Client Credentials API
  slug: umbralabinc-client-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/umbralabinc/openapi/umbralabinc-client-credentials-api-openapi.yml
- filename: umbralabinc-collections-api-openapi.yml
  format: yaml
  label: Umbra Collections API
  slug: umbralabinc-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/umbralabinc/openapi/umbralabinc-collections-api-openapi.yml
- filename: umbralabinc-collectmetadata-api-openapi.yml
  format: yaml
  label: Umbra Collect Metadata API
  slug: umbralabinc-collectmetadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/umbralabinc/openapi/umbralabinc-collectmetadata-api-openapi.yml
- filename: umbralabinc-collects-api-openapi.yml
  format: yaml
  label: Umbra Collects API
  slug: umbralabinc-collects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/umbralabinc/openapi/umbralabinc-collects-api-openapi.yml
- filename: umbralabinc-contracts-api-openapi.yml
  format: yaml
  label: Umbra Contracts API
  slug: umbralabinc-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/umbralabinc/openapi/umbralabinc-contracts-api-openapi.yml
- filename: umbralabinc-deliveryconfig-api-openapi.yml
  format: yaml
  label: Umbra Delivery Config API
  slug: umbralabinc-deliveryconfig-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/umbralabinc/openapi/umbralabinc-deliveryconfig-api-openapi.yml
- filename: umbralabinc-direct-downlink-comms-api-openapi.yml
  format: yaml
  label: Umbra Direct Downlink Comms API
  slug: umbralabinc-direct-downlink-comms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/umbralabinc/openapi/umbralabinc-direct-downlink-comms-api-openapi.yml
- filename: umbralabinc-direct-downlink-sites-api-openapi.yml
  format: yaml
  label: Umbra Direct Downlink Sites API
  slug: umbralabinc-direct-downlink-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/umbralabinc/openapi/umbralabinc-direct-downlink-sites-api-openapi.yml
- filename: umbralabinc-feasibility-api-openapi.yml
  format: yaml
  label: Umbra Feasibility API
  slug: umbralabinc-feasibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/umbralabinc/openapi/umbralabinc-feasibility-api-openapi.yml
- filename: umbralabinc-organizations-api-openapi.yml
  format: yaml
  label: Umbra Organizations API
  slug: umbralabinc-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/umbralabinc/openapi/umbralabinc-organizations-api-openapi.yml
- filename: umbralabinc-preview-image-api-openapi.yml
  format: yaml
  label: Umbra Preview Image API
  slug: umbralabinc-preview-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/umbralabinc/openapi/umbralabinc-preview-image-api-openapi.yml
- filename: umbralabinc-product-constraints-api-openapi.yml
  format: yaml
  label: Umbra Product Constraints API
  slug: umbralabinc-product-constraints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/umbralabinc/openapi/umbralabinc-product-constraints-api-openapi.yml
- filename: umbralabinc-redelivery-api-openapi.yml
  format: yaml
  label: Umbra Redelivery API
  slug: umbralabinc-redelivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/umbralabinc/openapi/umbralabinc-redelivery-api-openapi.yml
- filename: umbralabinc-restricted-access-areas-api-openapi.yml
  format: yaml
  label: Umbra Restricted Access Areas API
  slug: umbralabinc-restricted-access-areas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/umbralabinc/openapi/umbralabinc-restricted-access-areas-api-openapi.yml
- filename: umbralabinc-rev-passes-api-openapi.yml
  format: yaml
  label: Umbra Rev Passes API
  slug: umbralabinc-rev-passes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/umbralabinc/openapi/umbralabinc-rev-passes-api-openapi.yml
- filename: umbralabinc-search-api-openapi.yml
  format: yaml
  label: Umbra Search API
  slug: umbralabinc-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/umbralabinc/openapi/umbralabinc-search-api-openapi.yml
- filename: umbralabinc-tasks-api-openapi.yml
  format: yaml
  label: Umbra Tasks API
  slug: umbralabinc-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/umbralabinc/openapi/umbralabinc-tasks-api-openapi.yml
- filename: umbralabinc-thumbnail-api-openapi.yml
  format: yaml
  label: Umbra Thumbnail API
  slug: umbralabinc-thumbnail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/umbralabinc/openapi/umbralabinc-thumbnail-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Umbra Authentication
name_suffix: Authentication
oauth_flows: []
overview: Umbra secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Umbra
provider_slug: umbralabinc
scheme_count: 2
schemes:
- bearerFormat: JWT
  description: Temporary access token copied from the Canopy account page (https://canopy.umbra.space/account). "Tokens are valid for multiple requests, but expire after 24 hours."
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/umbralabinc-admin-api-openapi.yml
  - openapi/umbralabinc-delivery-api-openapi.yml
  - openapi/umbralabinc-stac-api-v2-api-openapi.yml
  - openapi/umbralabinc-stac-archive-api-openapi.yml
  - openapi/umbralabinc-tasking-api-openapi.yml
  - openapi/umbralabinc-tiles-api-openapi.yml
  - https://docs.canopy.umbra.space/docs/authentication.md
  type: http
- audience: https://api.canopy.umbra.space
  description: The OAuth2 client-credentials workflow for machine-to-machine use. Credentials are created on the Organization page under the Authentication tab. "Client credentials (`client_id` and `client_secret`) are **scoped to your organization**. Each organization has one shared set of credentials that any user can rotate or delete." Credentials can also be managed through the Admin API at /m2m/token (get_token, create_token, rotate_token, delete_token). No OAuth scopes are documented.
  flow: clientCredentials
  name: clientCredentials
  sources:
  - https://docs.canopy.umbra.space/docs/authentication-via-client-credentials.md
  tokenUrl: https://auth.canopy.umbra.space/oauth/token
  token_lifetime_seconds: 86400
  type: oauth2
slug: umbralabinc-authentication
source_filename: umbralabinc-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.canopy.umbra.space/docs/authenticate.md\ndocs: https://docs.canopy.umbra.space/docs/authenticate\nsummary:\n  types:\n  - http\n  - oauth2\n  note: 'Every Canopy API call sends an Authorization Bearer header (Authorization: Bearer <ACCESS_TOKEN>). The\n    docs describe two ways to get the same type of Bearer token. The OpenAPI files declare only an http bearer scheme.\n    They do not model the OAuth2 client-credentials flow, which the docs document.'\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: Temporary access token copied from the Canopy account page (https://canopy.umbra.space/account).\n    \"Tokens are valid for multiple requests, but expire after 24 hours.\"\n  sources:\n  - openapi/umbralabinc-admin-api-openapi.yml\n  - openapi/umbralabinc-delivery-api-openapi.yml\n  - openapi/umbralabinc-stac-api-v2-api-openapi.yml\n  - openapi/umbralabinc-stac-archive-api-openapi.yml\n\
  \  - openapi/umbralabinc-tasking-api-openapi.yml\n  - openapi/umbralabinc-tiles-api-openapi.yml\n  - https://docs.canopy.umbra.space/docs/authentication.md\n- name: clientCredentials\n  type: oauth2\n  flow: clientCredentials\n  tokenUrl: https://auth.canopy.umbra.space/oauth/token\n  audience: https://api.canopy.umbra.space\n  token_lifetime_seconds: 86400\n  description: The OAuth2 client-credentials workflow for machine-to-machine use. Credentials are created on the\n    Organization page under the Authentication tab. \"Client credentials (`client_id` and `client_secret`) are **scoped\n    to your organization**. Each organization has one shared set of credentials that any user can rotate or delete.\"\n    Credentials can also be managed through the Admin API at /m2m/token (get_token, create_token, rotate_token,\n    delete_token). No OAuth scopes are documented.\n  sources:\n  - https://docs.canopy.umbra.space/docs/authentication-via-client-credentials.md\nsandbox_tokens: Sandbox requests\
  \ need a separate token, obtained with the Sandbox toggle active in the Canopy app.\n  Tokens are valid only in the environment that issued them.\ndocs_pages:\n- https://docs.canopy.umbra.space/docs/authenticate\n- https://docs.canopy.umbra.space/docs/authentication\n- https://docs.canopy.umbra.space/docs/authentication-via-client-credentials\n"
source_yaml_url: https://artifacts.apis.io/umbralabinc/authentication/umbralabinc-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Space
- Satellites
- Synthetic Aperture Radar
- Remote Sensing
- Earth Observation
- Geospatial
---
