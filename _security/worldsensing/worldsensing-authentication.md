---
anonymous_access: false
api_key_in: []
api_specs:
- filename: worldsensing-openapi-generated.yml
  format: yaml
  label: Worldsensing API
  slug: worldsensing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worldsensing/openapi/_ae-authored/worldsensing-openapi-generated.yml
auth_types: []
description: 'Worldsensing publishes no API authentication documentation (its Zendesk help center at worldsensing.zendesk.com is login-gated: the Help Center search endpoint answered 401). The only public description of how a client authenticates to a Worldsensing API comes from a third party: Bentley''s iTwin IoT guide for its "Worldsensing CMT Edge API connection", which asks for the CMT Edge Network ID, Gateway ID, and "your CMT Edge username used for logging into the application" plus the matching password. That is, the CMT Edge API is reached with the same username/password as the CMT Edge web app. The wire-level scheme (HTTP Basic, session or token exchange) is not stated. No CMT Cloud API authentication is documented anywhere public. An earlier extraction this run had wrongly taken Zendesk''s own developer-docs auth schemes as Worldsensing''s; it has been replaced.'
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Worldsensing Authentication
name_suffix: Authentication
oauth_flows: []
overview: Worldsensing declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Worldsensing
provider_slug: worldsensing
scheme_count: 1
schemes:
- documented_by: third-party (Bentley iTwin IoT)
  evidence: Username- Input your CMT Edge username used for logging into the application. Password- Input your CMT Edge password used for logging into the application.
  product: CMT Edge
  type: username-password
  wire_scheme: unknown
slug: worldsensing-authentication
source_filename: worldsensing-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://communities.bentley.com/products/itwin-iot/w/itwin-iot-wiki/66557/worldsensing-cmt-edge-api-connection\ndescription: >-\n  Worldsensing publishes no API authentication documentation (its Zendesk help center at\n  worldsensing.zendesk.com is login-gated: the Help Center search endpoint answered 401). The only\n  public description of how a client authenticates to a Worldsensing API comes from a third party:\n  Bentley's iTwin IoT guide for its \"Worldsensing CMT Edge API connection\", which asks for the CMT Edge\n  Network ID, Gateway ID, and \"your CMT Edge username used for logging into the application\" plus the\n  matching password. That is, the CMT Edge API is reached with the same username/password as the CMT\n  Edge web app. The wire-level scheme (HTTP Basic, session or token exchange) is not stated. No\n  CMT Cloud API authentication is documented anywhere public. An earlier extraction this run had\n  wrongly\
  \ taken Zendesk's own developer-docs auth schemes as Worldsensing's; it has been replaced.\nschemes:\n- type: username-password\n  product: CMT Edge\n  documented_by: third-party (Bentley iTwin IoT)\n  evidence: \"Username- Input your CMT Edge username used for logging into the application. Password- Input your CMT Edge password used for logging into the application.\"\n  wire_scheme: unknown\ndocs: null\n"
source_yaml_url: https://artifacts.apis.io/worldsensing/authentication/worldsensing-authentication.yml
summary_line: 1 scheme
tags:
- Company
- IoT
- Remote Monitoring
- Geotechnical Monitoring
- Structural Health Monitoring
- Mining
- Construction
- Infrastructure
- Wireless Sensors
---
