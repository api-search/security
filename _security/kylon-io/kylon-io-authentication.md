---
anonymous_access: false
api_key_in: []
api_specs:
- filename: kylon-io-catalog-api-openapi.yml
  format: yaml
  label: Kylon Catalog API
  slug: kylon-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kylon-io/openapi/kylon-io-catalog-api-openapi.yml
- filename: kylon-io-connections-api-openapi.yml
  format: yaml
  label: Kylon Connections API
  slug: kylon-io-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kylon-io/openapi/kylon-io-connections-api-openapi.yml
- filename: kylon-io-demo-api-openapi.yml
  format: yaml
  label: Kylon Demo API
  slug: kylon-io-demo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kylon-io/openapi/kylon-io-demo-api-openapi.yml
- filename: kylon-io-execution-api-openapi.yml
  format: yaml
  label: Kylon Execution API
  slug: kylon-io-execution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kylon-io/openapi/kylon-io-execution-api-openapi.yml
- filename: kylon-io-help-center-api-openapi.yml
  format: yaml
  label: Kylon Help Center API
  slug: kylon-io-help-center-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kylon-io/openapi/kylon-io-help-center-api-openapi.yml
- filename: kylon-io-toolkits-api-openapi.yml
  format: yaml
  label: Kylon Toolkits API
  slug: kylon-io-toolkits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kylon-io/openapi/kylon-io-toolkits-api-openapi.yml
auth_types: []
description: Kylon authenticates API calls using API keys that start with the `pak_` prefix. The key can be sent either in the `x‑api‑key` header or as a Bearer token in the `Authorization` header.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Kylon Authentication
name_suffix: Authentication
oauth_flows: []
overview: Kylon declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Kylon
provider_slug: kylon-io
scheme_count: 2
schemes:
- evidence: Authenticate Kylon proxy calls with an API key in the x-api-key or Authorization header, the accepted key types, request attribution and access rules.
  header: x-api-key
  how_to_obtain: Generate an API key (prefixed with `pak_`) in the Kylon UI; the key is supplied to agents at runtime or can be retrieved from the Kylon CLI settings.
  location: header
  name: Kylon API Key (x-api-key header)
  type: apiKey
- evidence: Authenticate Kylon proxy calls with an API key in the x-api-key or Authorization header, the accepted key types, request attribution and access rules.
  header: Authorization
  how_to_obtain: Generate an API key (prefixed with `pak_`) in the Kylon UI; the key is supplied to agents at runtime or can be retrieved from the Kylon CLI settings.
  location: header
  name: Kylon API Key (Authorization Bearer header)
  type: apiKey
slug: kylon-io-authentication
source_filename: kylon-io-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.kylon.io/authentication
source_yaml: "generated: '2026-12-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.kylon.io/authentication\nsources:\n- https://docs.kylon.io/authentication\n- https://docs.kylon.io/proxy/authentication\n- https://docs.kylon.io/ja/authentication\n- https://docs.kylon.io/cli/auth\ndescription: Kylon authenticates API calls using API keys that start with the `pak_` prefix. The key can be sent either in the `x‑api‑key` header\n  or as a Bearer token in the `Authorization` header.\nschemes:\n- type: apiKey\n  name: Kylon API Key (x-api-key header)\n  evidence: Authenticate Kylon proxy calls with an API key in the x-api-key or Authorization header, the accepted key types, request attribution\n    and access rules.\n  location: header\n  header: x-api-key\n  how_to_obtain: Generate an API key (prefixed with `pak_`) in the Kylon UI; the key is supplied to agents at runtime or can be retrieved from\n    the Kylon CLI settings.\n- type: apiKey\n  name: Kylon\
  \ API Key (Authorization Bearer header)\n  evidence: Authenticate Kylon proxy calls with an API key in the x-api-key or Authorization header, the accepted key types, request attribution\n    and access rules.\n  location: header\n  header: Authorization\n  how_to_obtain: Generate an API key (prefixed with `pak_`) in the Kylon UI; the key is supplied to agents at runtime or can be retrieved from\n    the Kylon CLI settings.\nnote: No OAuth2, HTTP basic, bearer, JWT, HMAC, or mTLS schemes are documented.\ndocs: https://docs.kylon.io/authentication\n"
source_yaml_url: https://artifacts.apis.io/kylon-io/authentication/kylon-io-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Automation
- Collaboration
- Productivity
- Software-as-a-Service
---
