---
anonymous_access: false
api_key_in: []
api_specs:
- filename: voyage-labs-agents-api-openapi.yml
  format: yaml
  label: Voyage Labs Agents API
  slug: voyage-labs-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voyage-labs/openapi/voyage-labs-agents-api-openapi.yml
- filename: voyage-labs-booking-api-openapi.yml
  format: yaml
  label: Voyage Labs Booking API
  slug: voyage-labs-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voyage-labs/openapi/voyage-labs-booking-api-openapi.yml
- filename: voyage-labs-health-api-openapi.yml
  format: yaml
  label: Voyage Labs Health API
  slug: voyage-labs-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voyage-labs/openapi/voyage-labs-health-api-openapi.yml
- filename: voyage-labs-hotels-api-openapi.yml
  format: yaml
  label: Voyage Labs Hotels API
  slug: voyage-labs-hotels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voyage-labs/openapi/voyage-labs-hotels-api-openapi.yml
- filename: voyage-labs-internal-api-openapi.yml
  format: yaml
  label: Voyage Labs Internal API
  slug: voyage-labs-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voyage-labs/openapi/voyage-labs-internal-api-openapi.yml
- filename: voyage-labs-reference-api-openapi.yml
  format: yaml
  label: Voyage Labs Reference API
  slug: voyage-labs-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voyage-labs/openapi/voyage-labs-reference-api-openapi.yml
- filename: voyage-labs-search-api-openapi.yml
  format: yaml
  label: Voyage Labs Search API
  slug: voyage-labs-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voyage-labs/openapi/voyage-labs-search-api-openapi.yml
- filename: voyage-labs-traveller-api-openapi.yml
  format: yaml
  label: Voyage Labs Traveller API
  slug: voyage-labs-traveller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voyage-labs/openapi/voyage-labs-traveller-api-openapi.yml
- filename: voyage-labs-r-api-openapi.yml
  format: yaml
  label: Voyage Labs R API
  slug: voyage-labs-r-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voyage-labs/openapi/voyage-labs-r-api-openapi.yml
auth_types: []
description: Voyage Labs uses API keys that are sent in a request header.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Voyage Labs Authentication
name_suffix: Authentication
oauth_flows: []
overview: Voyage Labs declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Voyage Labs
provider_slug: voyage-labs
scheme_count: 2
schemes:
- evidence: 'Send the key in the `X-API-Key` header:'
  header: X-API-Key
  how_to_obtain: Create a key in the console (see “Get a key” in the Quickstart).
  location: header
  name: X-API-Key
  type: apiKey
- evidence: '`Authorization: Bearer` is read as well, for clients that only know that form:'
  header: Authorization
  how_to_obtain: Create a key in the console (see “Get a key” in the Quickstart).
  location: header
  name: Authorization
  type: http-bearer
slug: voyage-labs-authentication
source_filename: voyage-labs-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.voyagelabs.ai/authentication.md
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.voyagelabs.ai/authentication.md\nsources:\n- https://docs.voyagelabs.ai/authentication.md\n- https://developer.voyagelabs.ai/invite\n- https://docs.voyagelabs.ai/quickstart.md\ndescription: Voyage Labs uses API keys that are sent in a request header.\nschemes:\n- type: apiKey\n  name: X-API-Key\n  evidence: 'Send the key in the `X-API-Key` header:'\n  location: header\n  header: X-API-Key\n  how_to_obtain: Create a key in the console (see “Get a key” in the Quickstart).\n- type: http-bearer\n  name: Authorization\n  evidence: '`Authorization: Bearer` is read as well, for clients that only know that form:'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key in the console (see “Get a key” in the Quickstart).\ndocs: https://docs.voyagelabs.ai/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/voyage-labs/authentication/voyage-labs-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Travel
- Flights
- Hotels
- Search
- AI Agents
- MCP
- Travel Booking
---
