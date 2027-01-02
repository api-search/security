---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: soax-web-data-api-openapi.yml
  format: yaml
  label: SOAX Web Data API
  slug: soax-web-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soax/openapi/soax-web-data-api-openapi.yml
- filename: soax-ecommerce-data-api-openapi.yml
  format: yaml
  label: SOAX Ecommerce Data API
  slug: soax-ecommerce-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soax/openapi/soax-ecommerce-data-api-openapi.yml
- filename: soax-geo-targeting-api-openapi.yml
  format: yaml
  label: SOAX Geo Targeting API
  slug: soax-geo-targeting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soax/openapi/soax-geo-targeting-api-openapi.yml
- filename: soax-ip-whitelist-api-openapi.yml
  format: yaml
  label: SOAX IP Whitelist API
  slug: soax-ip-whitelist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soax/openapi/soax-ip-whitelist-api-openapi.yml
- filename: soax-serp-data-api-openapi.yml
  format: yaml
  label: SOAX SERP Data API
  slug: soax-serp-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soax/openapi/soax-serp-data-api-openapi.yml
- filename: soax-account-api-openapi.yml
  format: yaml
  label: SOAX Account API
  slug: soax-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soax/openapi/soax-account-api-openapi.yml
- filename: soax-analytics-api-openapi.yml
  format: yaml
  label: SOAX Analytics API
  slug: soax-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soax/openapi/soax-analytics-api-openapi.yml
- filename: soax-api-keys-api-openapi.yml
  format: yaml
  label: SOAX API Keys API
  slug: soax-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soax/openapi/soax-api-keys-api-openapi.yml
- filename: soax-firewall-api-openapi.yml
  format: yaml
  label: SOAX Firewall API
  slug: soax-firewall-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soax/openapi/soax-firewall-api-openapi.yml
- filename: soax-locations-api-openapi.yml
  format: yaml
  label: SOAX Locations API
  slug: soax-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soax/openapi/soax-locations-api-openapi.yml
- filename: soax-packages-api-openapi.yml
  format: yaml
  label: SOAX Packages API
  slug: soax-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soax/openapi/soax-packages-api-openapi.yml
- filename: soax-stateful-sessions-api-openapi.yml
  format: yaml
  label: SOAX Stateful Sessions API
  slug: soax-stateful-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soax/openapi/soax-stateful-sessions-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: SOAX Authentication
name_suffix: Authentication
oauth_flows: []
overview: SOAX secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: SOAX
provider_slug: soax
scheme_count: 2
schemes:
- description: Your SOAX API key from the Profile tab in your dashboard
  in: header
  name: APIKeyHeader
  parameter: api-key
  sources:
  - openapi/soax-proxy-management-api-openapi.yml
  type: apiKey
- description: SOAX API key from your dashboard Scraper APIs section
  in: header
  name: APIKeyHeader
  parameter: X-SOAX-API-Secret
  sources:
  - openapi/soax-web-data-api-openapi.yml
  type: apiKey
slug: soax-authentication
source_filename: soax-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/soax-proxy-management-api-openapi.yml, openapi/soax-web-data-api-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: APIKeyHeader\n  type: apiKey\n  in: header\n  parameter: api-key\n  description: Your SOAX API key from the Profile tab in your dashboard\n  sources:\n  - openapi/soax-proxy-management-api-openapi.yml\n- name: APIKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-SOAX-API-Secret\n  description: SOAX API key from your dashboard Scraper APIs section\n  sources:\n  - openapi/soax-web-data-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/soax/authentication/soax-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Proxy
- Web Scraping
- Residential Proxies
- Mobile Proxies
- Datacenter Proxies
- Data Extraction
- Anti-Bot Bypass
---
