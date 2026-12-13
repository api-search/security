---
anonymous_access: false
api_key_in: []
api_specs:
- filename: proxmint-customer-api-api-openapi.yml
  format: yaml
  label: Proxmint Customer API
  slug: proxmint-customer-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxmint/openapi/proxmint-customer-api-api-openapi.yml
- filename: proxmint-free-proxies-api-openapi.yml
  format: yaml
  label: Proxmint Free proxies API
  slug: proxmint-free-proxies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxmint/openapi/proxmint-free-proxies-api-openapi.yml
- filename: proxmint-geolocation-api-openapi.yml
  format: yaml
  label: Proxmint Geolocation API
  slug: proxmint-geolocation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxmint/openapi/proxmint-geolocation-api-openapi.yml
auth_types: []
description: Authentication methods published on Proxmint documentation
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Proxmint Authentication
name_suffix: Authentication
oauth_flows: []
overview: Proxmint declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Proxmint
provider_slug: proxmint
scheme_count: 2
schemes:
- evidence: Create a key under Settings in the dashboard and send it as a bearer token.
  header: Authorization
  how_to_obtain: Create a key in the Settings section of the dashboard; keys start with pmk_
  location: header
  name: API Bearer Token
  type: http-bearer
- evidence: Every product you buy has its own username and password.
  how_to_obtain: Credentials (username and password) are shown on the product’s page in the dashboard
  location: proxy_url
  name: Proxy Basic Authentication
  type: http-basic
slug: proxmint-authentication
source_filename: proxmint-authentication.yml
source_heading: Authentication Profile
source_url: https://proxmint.com/docs/quickstart
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://proxmint.com/docs/quickstart\nsources:\n- https://proxmint.com/docs/quickstart\n- https://proxmint.com/docs/api\ndescription: Authentication methods published on Proxmint documentation\nschemes:\n- type: http-bearer\n  name: API Bearer Token\n  evidence: Create a key under Settings in the dashboard and send it as a bearer token.\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key in the Settings section of the dashboard; keys start with pmk_\n- type: http-basic\n  name: Proxy Basic Authentication\n  evidence: Every product you buy has its own username and password.\n  location: proxy_url\n  how_to_obtain: Credentials (username and password) are shown on the product’s page in the dashboard\nnote: No OAuth2 flows are documented.\ndocs: https://proxmint.com/docs/quickstart\n"
source_yaml_url: https://artifacts.apis.io/proxmint/authentication/proxmint-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Proxy
- Web Scraping
- Billing
- Geo-Targeting
---
