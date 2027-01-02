---
anonymous_access: false
api_key_in: []
api_specs:
- filename: trackvia-apps-api-openapi.yml
  format: yaml
  label: Trackvia Apps API
  slug: trackvia-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackvia/openapi/trackvia-apps-api-openapi.yml
- filename: trackvia-attachments-api-openapi.yml
  format: yaml
  label: Trackvia Attachments API
  slug: trackvia-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackvia/openapi/trackvia-attachments-api-openapi.yml
- filename: trackvia-files-api-openapi.yml
  format: yaml
  label: Trackvia Files API
  slug: trackvia-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackvia/openapi/trackvia-files-api-openapi.yml
- filename: trackvia-integrations-api-openapi.yml
  format: yaml
  label: Trackvia Integrations API
  slug: trackvia-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackvia/openapi/trackvia-integrations-api-openapi.yml
- filename: trackvia-records-api-openapi.yml
  format: yaml
  label: Trackvia Records API
  slug: trackvia-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackvia/openapi/trackvia-records-api-openapi.yml
- filename: trackvia-users-api-openapi.yml
  format: yaml
  label: Trackvia Users API
  slug: trackvia-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackvia/openapi/trackvia-users-api-openapi.yml
- filename: trackvia-views-api-openapi.yml
  format: yaml
  label: Trackvia Views API
  slug: trackvia-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackvia/openapi/trackvia-views-api-openapi.yml
auth_types: []
description: Authentication methods for TrackVia API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Trackvia Authentication
name_suffix: Authentication
oauth_flows: []
overview: Trackvia declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Trackvia
provider_slug: trackvia
scheme_count: 1
schemes:
- evidence: This API Key should be used as the value of the user_key query string parameter in the of API requests.
  how_to_obtain: Navigate to API Access from inside of your Account Settings to create an API Key.
  location: query
  name: user_key
  type: apiKey
slug: trackvia-authentication
source_filename: trackvia-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.trackvia.com/getting-started-with-the-api/api-keys/
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.trackvia.com/getting-started-with-the-api/api-keys/\nsources:\n- https://developer.trackvia.com/getting-started-with-the-api/api-keys/\n- https://developer.trackvia.com/getting-started-with-the-api/tokens/\n- https://developer.trackvia.com/getting-started-with-the-api/api-users/\n- https://developer.trackvia.com/getting-started-with-the-api/base-url-and-protocol/\ndescription: Authentication methods for TrackVia API\nschemes:\n- type: apiKey\n  name: user_key\n  evidence: This API Key should be used as the value of the user_key query string parameter in the of API requests.\n  location: query\n  how_to_obtain: Navigate to API Access from inside of your Account Settings to create an API Key.\nnote: No OAuth2, HTTP Bearer, or other authentication schemes are documented on the provided pages.\ndocs: https://developer.trackvia.com/getting-started-with-the-api/api-keys/\n"
source_yaml_url: https://artifacts.apis.io/trackvia/authentication/trackvia-authentication.yml
summary_line: 1 scheme
tags:
- Low-Code
- field operations software
- Workflow Automation
- Asset Management
- Work Order Management
- safety compliance
- Inventory Control
- Artificial Intelligence
---
