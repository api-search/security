---
anonymous_access: false
api_key_in: []
api_specs:
- filename: aapanel-com-databases-mysql-api-openapi.yml
  format: yaml
  label: aaPanel Databases (MySQL) API
  slug: aapanel-databases-mysql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aapanel-com/openapi/aapanel-com-databases-mysql-api-openapi.yml
- filename: aapanel-com-website-php-project-api-openapi.yml
  format: yaml
  label: aaPanel Website/PHP Project API
  slug: aapanel-com-website-php-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aapanel-com/openapi/aapanel-com-website-php-project-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: aaPanel Authentication
name_suffix: Authentication
oauth_flows: []
overview: aaPanel secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: aaPanel
provider_slug: aapanel-com
scheme_count: 1
schemes:
- algorithm: request_token = md5(string(request_time) + md5(api_sk))
  evidence:
  - https://www.aapanel.com/docs/api/api-list.html
  - https://www.aapanel.com/Document/api.pdf
  in: query
  ip_whitelist: required
  key_source: panel Settings > API (API secret key)
  name: request-signature
  parameters:
  - request_time
  - request_token
  type: apiKey
slug: aapanel-com-authentication
source_filename: aapanel-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: searched\nsource: https://www.aapanel.com/docs/api/api-list.html\ndocs: https://www.aapanel.com/docs/api/api-list.html\nsummary: Each self-hosted panel has its own API, switched on under Settings > API, where the operator sets an IP whitelist and obtains an API secret key. Every request carries request_time (current Unix timestamp) and request_token = md5(string(request_time) + md5(api_secret_key)); calls from IPs not on the whitelist are denied. The PDF reference says to use POST and to keep and resend the session cookie.\nschemes:\n- name: request-signature\n  type: apiKey\n  in: query\n  parameters:\n  - request_time\n  - request_token\n  algorithm: request_token = md5(string(request_time) + md5(api_sk))\n  key_source: panel Settings > API (API secret key)\n  ip_whitelist: required\n  evidence:\n  - https://www.aapanel.com/docs/api/api-list.html\n  - https://www.aapanel.com/Document/api.pdf\n"
source_yaml_url: https://artifacts.apis.io/aapanel-com/authentication/aapanel-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Hosting Control Panel
- Server Management
- Web Hosting
- Self-Hosted
- Open Source
- Databases
- DevOps
---
