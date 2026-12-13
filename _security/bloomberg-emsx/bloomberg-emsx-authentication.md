---
anonymous_access: false
api_key_in: []
api_specs:
- filename: bloomberg-emsx-brokers-api-openapi.yml
  format: yaml
  label: Bloomberg EMSX Brokers API
  slug: bloomberg-emsx-brokers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomberg-emsx/openapi/bloomberg-emsx-brokers-api-openapi.yml
- filename: bloomberg-emsx-field-lists-api-openapi.yml
  format: yaml
  label: Bloomberg EMSX Field Lists API
  slug: bloomberg-emsx-field-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomberg-emsx/openapi/bloomberg-emsx-field-lists-api-openapi.yml
- filename: bloomberg-emsx-fills-api-openapi.yml
  format: yaml
  label: Bloomberg EMSX Fills API
  slug: bloomberg-emsx-fills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomberg-emsx/openapi/bloomberg-emsx-fills-api-openapi.yml
- filename: bloomberg-emsx-orders-api-openapi.yml
  format: yaml
  label: Bloomberg EMSX Orders API
  slug: bloomberg-emsx-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomberg-emsx/openapi/bloomberg-emsx-orders-api-openapi.yml
- filename: bloomberg-emsx-routes-api-openapi.yml
  format: yaml
  label: Bloomberg EMSX Routes API
  slug: bloomberg-emsx-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomberg-emsx/openapi/bloomberg-emsx-routes-api-openapi.yml
- filename: bloomberg-emsx-teams-api-openapi.yml
  format: yaml
  label: Bloomberg EMSX Teams API
  slug: bloomberg-emsx-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomberg-emsx/openapi/bloomberg-emsx-teams-api-openapi.yml
auth_types:
- bloomberg-session
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Bloomberg EMSX Authentication
name_suffix: Authentication
oauth_flows: []
overview: Bloomberg EMSX secures its APIs with bloomberg-session across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Bloomberg EMSX
provider_slug: bloomberg-emsx
scheme_count: 2
schemes:
- description: Connecting and creating a session object for EMSX API uses BBCOMM for desktop and AuthID or EMRSID + IP Address for server side EMSX API access.
  host: localhost
  name: desktop-bbcomm
  port: 8194
  source: https://emsx-api-doc.readthedocs.io/en/latest/programmable/session.html
  type: bloomberg-session
- description: Server-side EMSX API authorizes with an AuthID or EMRSID plus IP address.
  name: server-side-authid
  source: https://emsx-api-doc.readthedocs.io/en/latest/programmable/session.html
  type: bloomberg-session
slug: bloomberg-emsx-authentication
source_filename: bloomberg-emsx-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: searched\nsource: https://emsx-api-doc.readthedocs.io/en/latest/programmable/session.html\ndocs: https://emsx-api-doc.readthedocs.io/en/latest/programmable/session.html\nsummary:\n  types:\n  - bloomberg-session\nnote: EMSX API is not an HTTP API. It is a Bloomberg API 3.0 (BLPAPI) service opened inside a session; there are no OAuth, API-key or bearer schemes.\nschemes:\n- name: desktop-bbcomm\n  type: bloomberg-session\n  description: \"Connecting and creating a session object for EMSX API uses BBCOMM for desktop and AuthID or EMRSID + IP Address for server side EMSX API access.\"\n  host: localhost\n  port: 8194\n  source: https://emsx-api-doc.readthedocs.io/en/latest/programmable/session.html\n- name: server-side-authid\n  type: bloomberg-session\n  description: Server-side EMSX API authorizes with an AuthID or EMRSID plus IP address.\n  source: https://emsx-api-doc.readthedocs.io/en/latest/programmable/session.html\nprerequisites:\n- \"\
  Signed ETORSA, Bloomberg Electronic Trading & Order Routing Services Agreement and applicable country legal paperwork, including FIET are required.\"\n- \"Enable EMSX API per UUID by the Global EMSX Trade Desk for Test (Beta) and Production.\"\nprerequisites_source: https://emsx-api-doc.readthedocs.io/en/latest/introduction.html\n"
source_yaml_url: https://artifacts.apis.io/bloomberg-emsx/authentication/bloomberg-emsx-authentication.yml
summary_line: bloomberg-session · 2 schemes
tags:
- Bloomberg
- Execution Management
- Financial Services
- Order Management
- Trading
---
