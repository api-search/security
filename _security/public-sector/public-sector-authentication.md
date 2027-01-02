---
anonymous_access: false
api_key_in: []
api_specs:
- filename: public-sector-collections-api-openapi.yml
  format: yaml
  label: Public Sector Collections API
  slug: public-sector-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/public-sector/openapi/public-sector-collections-api-openapi.yml
- filename: public-sector-packages-api-openapi.yml
  format: yaml
  label: Public Sector Packages API
  slug: public-sector-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/public-sector/openapi/public-sector-packages-api-openapi.yml
- filename: public-sector-published-api-openapi.yml
  format: yaml
  label: Public Sector Published API
  slug: public-sector-published-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/public-sector/openapi/public-sector-published-api-openapi.yml
- filename: public-sector-related-api-openapi.yml
  format: yaml
  label: Public Sector Related API
  slug: public-sector-related-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/public-sector/openapi/public-sector-related-api-openapi.yml
- filename: public-sector-search-api-openapi.yml
  format: yaml
  label: Public Sector Search API
  slug: public-sector-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/public-sector/openapi/public-sector-search-api-openapi.yml
auth_types: []
description: Authentication methods for Socrata APIs
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Public Sector Authentication
name_suffix: Authentication
oauth_flows: []
overview: Public Sector declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Public Sector
provider_slug: public-sector
scheme_count: 2
schemes:
- evidence: Requests can be authenticated using HTTP Basic Authentication . You can use your HTTP library’s Basic Auth feature to pass your credentials.
  header: Authorization
  how_to_obtain: Use your username and password or an API key and secret pair. API keys can be created and managed via the Socrata API Keys documentation.
  location: header
  name: HTTP Basic Authentication
  type: http-basic
- authorize_url: https://soda.demo.socrata.com/oauth/authorize?client_id=YOUR_AUTH_TOKEN&response_type=code&redirect_uri=YOUR_REDIRECT_URI
  evidence: We support a subset of OAuth 2.0 — the server-based flow with a callback URL — which we believe is more secure than the other flows in the specification.
  flows:
  - authorization_code
  how_to_obtain: Register your application to receive an app token (client_id) and a secret token (client_secret).
  name: OAuth 2.0
  type: oauth2
slug: public-sector-authentication
source_filename: public-sector-authentication.yml
source_heading: Authentication Profile
source_url: https://dev.socrata.com/docs/other/api-keys.html
source_yaml: "generated: '2026-12-17'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://dev.socrata.com/docs/other/api-keys.html\nsources:\n- https://dev.socrata.com/docs/other/api-keys.html\n- https://dev.socrata.com/docs/authentication.html\n- https://dev.socrata.com/docs/authentication\n- https://dev.socrata.com/blog/2014/10/15/app-tokens-registrations-developer-spotlight.html\ndescription: Authentication methods for Socrata APIs\nschemes:\n- type: http-basic\n  name: HTTP Basic Authentication\n  evidence: Requests can be authenticated using HTTP Basic Authentication . You can use your HTTP library’s Basic Auth feature to pass your credentials.\n  location: header\n  header: Authorization\n  how_to_obtain: Use your username and password or an API key and secret pair. API keys can be created and managed via the Socrata API Keys documentation.\n- type: oauth2\n  name: OAuth 2.0\n  evidence: We support a subset of OAuth 2.0 — the server-based flow with a callback\
  \ URL — which we believe is more secure than the other flows\n    in the specification.\n  flows:\n  - authorization_code\n  authorize_url: https://soda.demo.socrata.com/oauth/authorize?client_id=YOUR_AUTH_TOKEN&response_type=code&redirect_uri=YOUR_REDIRECT_URI\n  how_to_obtain: Register your application to receive an app token (client_id) and a secret token (client_secret).\ndocs: https://dev.socrata.com/docs/other/api-keys.html\n"
source_yaml_url: https://artifacts.apis.io/public-sector/authentication/public-sector-authentication.yml
summary_line: 2 schemes
tags:
- Public Sector
- Government
- Federal
- States
- Local
- Civic Tech
- Open Data
- Regulations
- Procurement
- Open Government
- Topic
---
