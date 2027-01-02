---
anonymous_access: false
api_key_in: []
api_specs:
- filename: stratadb-io-companies-api-openapi.yml
  format: yaml
  label: StrataDB Companies API
  slug: stratadb-io-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stratadb-io/openapi/stratadb-io-companies-api-openapi.yml
- filename: stratadb-io-events-api-openapi.yml
  format: yaml
  label: StrataDB Events API
  slug: stratadb-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stratadb-io/openapi/stratadb-io-events-api-openapi.yml
- filename: stratadb-io-me-api-openapi.yml
  format: yaml
  label: StrataDB Me API
  slug: stratadb-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stratadb-io/openapi/stratadb-io-me-api-openapi.yml
- filename: stratadb-io-search-api-openapi.yml
  format: yaml
  label: StrataDB Search API
  slug: stratadb-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stratadb-io/openapi/stratadb-io-search-api-openapi.yml
- filename: stratadb-io-technologies-api-openapi.yml
  format: yaml
  label: StrataDB Technologies API
  slug: stratadb-io-technologies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stratadb-io/openapi/stratadb-io-technologies-api-openapi.yml
- filename: stratadb-io-watchlist-api-openapi.yml
  format: yaml
  label: StrataDB Watchlist API
  slug: stratadb-io-watchlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stratadb-io/openapi/stratadb-io-watchlist-api-openapi.yml
- filename: stratadb-io-webhooks-api-openapi.yml
  format: yaml
  label: StrataDB Webhooks API
  slug: stratadb-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stratadb-io/openapi/stratadb-io-webhooks-api-openapi.yml
auth_types:
- apiKey
description: Authentication schemes for StrataDB API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: StrataDB Authentication
name_suffix: Authentication
oauth_flows: []
overview: StrataDB secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: StrataDB
provider_slug: stratadb-io
scheme_count: 1
schemes:
- evidence: Send your key in the X-API-Key header on every request.
  header: X-API-Key
  how_to_obtain: Create a new key under API keys in your account; the key is shown once and must be stored securely.
  location: header
  name: X-API-Key
  type: apiKey
slug: stratadb-io-authentication
source_filename: stratadb-io-authentication.yml
source_heading: Authentication Profile
source_url: https://stratadb.io/docs/authentication
source_yaml: "generated: '2026-12-31'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://stratadb.io/docs/authentication\nsources:\n- https://stratadb.io/docs/authentication\n- https://stratadb.io/docs\ndescription: Authentication schemes for StrataDB API\nschemes:\n- type: apiKey\n  name: X-API-Key\n  evidence: Send your key in the X-API-Key header on every request.\n  location: header\n  header: X-API-Key\n  how_to_obtain: Create a new key under API keys in your account; the key is shown once and must be stored securely.\ndocs: https://stratadb.io/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/stratadb-io/authentication/stratadb-io-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Technology
- Data
- API
- Platform
---
