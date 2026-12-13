---
anonymous_access: false
api_key_in: []
api_specs:
- filename: laminarforge-dev-format-utils-api-openapi.yml
  format: yaml
  label: LaminarForge Format Utils API
  slug: laminarforge-dev-format-utils-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laminarforge-dev/openapi/laminarforge-dev-format-utils-api-openapi.yml
- filename: laminarforge-dev-platform-api-openapi.yml
  format: yaml
  label: LaminarForge Platform API
  slug: laminarforge-dev-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laminarforge-dev/openapi/laminarforge-dev-platform-api-openapi.yml
- filename: laminarforge-dev-agent-tools-api-openapi.yml
  format: yaml
  label: LaminarForge Agent Tools API
  slug: laminarforge-dev-agent-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laminarforge-dev/openapi/laminarforge-dev-agent-tools-api-openapi.yml
- filename: laminarforge-dev-business-utils-api-openapi.yml
  format: yaml
  label: LaminarForge Business Utils API
  slug: laminarforge-dev-business-utils-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laminarforge-dev/openapi/laminarforge-dev-business-utils-api-openapi.yml
- filename: laminarforge-dev-image-utils-api-openapi.yml
  format: yaml
  label: LaminarForge Image Utils API
  slug: laminarforge-dev-image-utils-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laminarforge-dev/openapi/laminarforge-dev-image-utils-api-openapi.yml
- filename: laminarforge-dev-pricing-api-openapi.yml
  format: yaml
  label: LaminarForge Pricing API
  slug: laminarforge-dev-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laminarforge-dev/openapi/laminarforge-dev-pricing-api-openapi.yml
- filename: laminarforge-dev-security-utils-api-openapi.yml
  format: yaml
  label: LaminarForge Security Utils API
  slug: laminarforge-dev-security-utils-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laminarforge-dev/openapi/laminarforge-dev-security-utils-api-openapi.yml
- filename: laminarforge-dev-text-utils-api-openapi.yml
  format: yaml
  label: LaminarForge Text Utils API
  slug: laminarforge-dev-text-utils-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laminarforge-dev/openapi/laminarforge-dev-text-utils-api-openapi.yml
- filename: laminarforge-dev-validation-utils-api-openapi.yml
  format: yaml
  label: LaminarForge Validation Utils API
  slug: laminarforge-dev-validation-utils-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laminarforge-dev/openapi/laminarforge-dev-validation-utils-api-openapi.yml
- filename: laminarforge-dev-vps-browser-api-openapi.yml
  format: yaml
  label: LaminarForge VPS Browser API
  slug: laminarforge-dev-vps-browser-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laminarforge-dev/openapi/laminarforge-dev-vps-browser-api-openapi.yml
- filename: laminarforge-dev-web-intel-api-openapi.yml
  format: yaml
  label: LaminarForge Web Intel API
  slug: laminarforge-dev-web-intel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/laminarforge-dev/openapi/laminarforge-dev-web-intel-api-openapi.yml
auth_types: []
description: 'LaminarForge authenticates two ways: API key (X-API-Key) Header: X-API-Key: lf_... , or Authorization: Bearer lf_... .'
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: LaminarForge Authentication
name_suffix: Authentication
oauth_flows: []
overview: LaminarForge declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: LaminarForge
provider_slug: laminarforge-dev
scheme_count: 2
schemes:
- evidence: 'LaminarForge authenticates two ways: API key (X-API-Key) Header: X-API-Key: lf_... , or Authorization: Bearer lf_... .'
  header: X-API-Key
  how_to_obtain: Get a key at /register (POST /v1/register ).
  location: header
  name: API Key
  type: apiKey
- evidence: 'LaminarForge authenticates two ways: API key (X-API-Key) Header: X-API-Key: lf_... , or Authorization: Bearer lf_... .'
  header: Authorization
  how_to_obtain: Get a key at /register (POST /v1/register ).
  location: header
  name: Bearer Token
  type: apiKey
slug: laminarforge-dev-authentication
source_filename: laminarforge-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://laminarforge.dev/docs/authentication
source_yaml: "generated: '2026-12-05'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://laminarforge.dev/docs/authentication\nsources:\n- https://laminarforge.dev/docs/authentication\n- https://lf-format-utils.laminarforge.dev/v1/register\n- https://laminarforge.dev/docs/quickstart\n- https://laminarforge.dev/docs/agent-onboarding.json\ndescription: 'LaminarForge authenticates two ways: API key (X-API-Key) Header: X-API-Key: lf_... , or Authorization: Bearer lf_... .'\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: 'LaminarForge authenticates two ways: API key (X-API-Key) Header: X-API-Key: lf_... , or Authorization: Bearer lf_... .'\n  location: header\n  header: X-API-Key\n  how_to_obtain: Get a key at /register (POST /v1/register ).\n- type: apiKey\n  name: Bearer Token\n  evidence: 'LaminarForge authenticates two ways: API key (X-API-Key) Header: X-API-Key: lf_... , or Authorization: Bearer lf_... .'\n  location: header\n  header: Authorization\n\
  \  how_to_obtain: Get a key at /register (POST /v1/register ).\ndocs: https://laminarforge.dev/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/laminarforge-dev/authentication/laminarforge-dev-authentication.yml
summary_line: 2 schemes
tags:
- API Marketplace
- Utilities
- Developer Tools
- Integration
- Cloud Services
---
