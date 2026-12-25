---
anonymous_access: false
api_key_in: []
api_specs:
- filename: gmapsscraper-io-openapi-generated.yml
  format: yaml
  label: GMaps Scraper API
  slug: gmapsscraper-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gmapsscraper-io/openapi/_ae-authored/gmapsscraper-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: GMaps Scraper Authentication
name_suffix: Authentication
oauth_flows: []
overview: GMaps Scraper declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: GMaps Scraper
provider_slug: gmapsscraper-io
scheme_count: 1
schemes:
- description: All requests require a Bearer API key, obtained from the dashboard (API Keys tab).
  format: 'Authorization: Bearer gmaps_sk_your_key_here'
  header: Authorization
  in: header
  key_prefix: gmaps_sk_
  name: bearer
  obtain: https://gmapsscraper.io/dashboard
  scheme: bearer
  type: http
slug: gmapsscraper-io-authentication
source_filename: gmapsscraper-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://gmapsscraper.io/api/v1/docs\ndocs: https://gmapsscraper.io/api/v1/docs\nname: GMaps Scraper authentication\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer gmaps_sk_your_key_here'\n  key_prefix: gmaps_sk_\n  description: All requests require a Bearer API key, obtained from the dashboard (API Keys tab).\n  obtain: https://gmapsscraper.io/dashboard\noauth2: false\n"
source_yaml_url: https://artifacts.apis.io/gmapsscraper-io/authentication/gmapsscraper-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Google Maps
- Web Scraping
- Lead Generation
- Business Data
- Data Enrichment
- Local Business
---
