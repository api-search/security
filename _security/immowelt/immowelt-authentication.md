---
anonymous_access: false
api_key_in: []
api_specs:
- filename: immowelt-getexportstatus-api-openapi.yml
  format: yaml
  label: Immowelt Get Export Status API
  slug: immowelt-getexportstatus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immowelt/openapi/immowelt-getexportstatus-api-openapi.yml
- filename: immowelt-health-api-openapi.yml
  format: yaml
  label: Immowelt Health API
  slug: immowelt-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immowelt/openapi/immowelt-health-api-openapi.yml
- filename: immowelt-lead-api-openapi.yml
  format: yaml
  label: Immowelt Lead API
  slug: immowelt-lead-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immowelt/openapi/immowelt-lead-api-openapi.yml
- filename: immowelt-leads-api-openapi.yml
  format: yaml
  label: Immowelt Leads API
  slug: immowelt-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immowelt/openapi/immowelt-leads-api-openapi.yml
- filename: immowelt-listing-api-openapi.yml
  format: yaml
  label: Immowelt Listing API
  slug: immowelt-listing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immowelt/openapi/immowelt-listing-api-openapi.yml
- filename: immowelt-media-api-openapi.yml
  format: yaml
  label: Immowelt Media API
  slug: immowelt-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immowelt/openapi/immowelt-media-api-openapi.yml
- filename: immowelt-project-api-openapi.yml
  format: yaml
  label: Immowelt Project API
  slug: immowelt-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immowelt/openapi/immowelt-project-api-openapi.yml
- filename: immowelt-requestlistingsexport-api-openapi.yml
  format: yaml
  label: Immowelt Request Listings Export API
  slug: immowelt-requestlistingsexport-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immowelt/openapi/immowelt-requestlistingsexport-api-openapi.yml
- filename: immowelt-webhook-api-openapi.yml
  format: yaml
  label: Immowelt Webhook API
  slug: immowelt-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immowelt/openapi/immowelt-webhook-api-openapi.yml
auth_types: []
description: Machine-to-Machine (M2M) authentication based on OAuth 2.0 with client_credentials grant type.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Immowelt Authentication
name_suffix: Authentication
oauth_flows: []
overview: Immowelt declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Immowelt
provider_slug: immowelt
scheme_count: 1
schemes:
- evidence: This API uses **Machine-to-Machine (M2M) authentication** based on OAuth 2.0 with `client_credentials` grant type.
  flows:
  - client_credentials
  how_to_obtain: client_id and client_secret are provided by Immowelt (and an optional intermediary_id for some APIs).
  name: OAuth 2.0 Client Credentials
  token_url: https://auth.apim.immowelt.de/oauth/token
  type: oauth2
slug: immowelt-authentication
source_filename: immowelt-authentication.yml
source_heading: Authentication Profile
source_url: https://227098cb35ba.eu.kongportals.com/apis/seeker-leads-de-v1/docs/m2m-authentication.md
source_yaml: "generated: '2026-10-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://227098cb35ba.eu.kongportals.com/apis/seeker-leads-de-v1/docs/m2m-authentication.md\nsources:\n- https://227098cb35ba.eu.kongportals.com/apis/seeker-leads-de-v1/docs/m2m-authentication.md\n- https://227098cb35ba.eu.kongportals.com/apis/export-listings-v1/docs/m2m-authentication.md\n- https://227098cb35ba.eu.kongportals.com/apis/import-listings-v1/docs/m2m-authentication.md\n- https://227098cb35ba.eu.kongportals.com/apis/seeker-leads-ingest-de-v1/docs/m2m-authentication.md\ndescription: Machine-to-Machine (M2M) authentication based on OAuth 2.0 with client_credentials grant type.\nschemes:\n- type: oauth2\n  name: OAuth 2.0 Client Credentials\n  evidence: This API uses **Machine-to-Machine (M2M) authentication** based on OAuth 2.0 with `client_credentials` grant type.\n  flows:\n  - client_credentials\n  token_url: https://auth.apim.immowelt.de/oauth/token\n  how_to_obtain:\
  \ client_id and client_secret are provided by Immowelt (and an optional intermediary_id for some APIs).\ndocs: https://227098cb35ba.eu.kongportals.com/apis/seeker-leads-de-v1/docs/m2m-authentication.md\n"
source_yaml_url: https://artifacts.apis.io/immowelt/authentication/immowelt-authentication.yml
summary_line: 1 scheme
tags:
- Real Estate
- Marketplace
- Germany
- Austria
- Property Listings
---
