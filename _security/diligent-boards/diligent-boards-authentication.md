---
anonymous_access: false
api_key_in: []
api_specs:
- filename: diligent-boards-openapi-generated.yml
  format: yaml
  label: Diligent API
  slug: diligent-boards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diligent-boards/openapi/_ae-authored/diligent-boards-openapi-generated.yml
auth_types: []
description: Authentication methods for Diligent Entities Reports API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Diligent Authentication
name_suffix: Authentication
oauth_flows: []
overview: Diligent declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Diligent
provider_slug: diligent-boards
scheme_count: 2
schemes:
- evidence: 'The table below shows example values for the request URL and the API key: Variable Name Value request_URL https://us.api.diligentcloudservices.com/entities X-Api-Key FXo06wgzIY8OBGxrUYmh3KZtdWRUetY33Q1NN4Ch'
  header: X-Api-Key
  how_to_obtain: Create a user for API access, then use the user credentials to log in to Entities and create an access token; the API key is provided in the API values document received after site configuration.
  location: header
  name: X-Api-Key
  type: apiKey
- evidence: All requests require authentication. The Entities Reports API uses the OAuth 2.0 authentication protocol.
  how_to_obtain: Create a user for API access and use the new user credentials to log in to Entities and create an access token.
  name: OAuth 2.0
  type: oauth2
slug: diligent-boards-authentication
source_filename: diligent-boards-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.diligent.com/api/entities
source_yaml: "generated: '2026-12-19'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.diligent.com/api/entities\nsources:\n- https://developer.diligent.com/api/entities\ndescription: Authentication methods for Diligent Entities Reports API\nschemes:\n- type: apiKey\n  name: X-Api-Key\n  evidence: 'The table below shows example values for the request URL and the API key: Variable Name Value request_URL https://us.api.diligentcloudservices.com/entities\n    X-Api-Key FXo06wgzIY8OBGxrUYmh3KZtdWRUetY33Q1NN4Ch'\n  location: header\n  header: X-Api-Key\n  how_to_obtain: Create a user for API access, then use the user credentials to log in to Entities and create an access token; the API key is\n    provided in the API values document received after site configuration.\n- type: oauth2\n  name: OAuth 2.0\n  evidence: All requests require authentication. The Entities Reports API uses the OAuth 2.0 authentication protocol.\n  how_to_obtain: Create a user for\
  \ API access and use the new user credentials to log in to Entities and create an access token.\ndocs: https://developer.diligent.com/api/entities\n"
source_yaml_url: https://artifacts.apis.io/diligent-boards/authentication/diligent-boards-authentication.yml
summary_line: 2 schemes
tags:
- Governance
- Risk Management
- Compliance
- GRC
- Board Management
- Audit
- Entity Management
- ESG
- Enterprise
---
