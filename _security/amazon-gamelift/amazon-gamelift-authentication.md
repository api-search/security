---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: amazon-gamelift-amazon-gamelift-api-openapi.yml
  format: yaml
  label: Amazon GameLift Amazon GameLift API
  slug: amazon-gamelift-amazon-gamelift-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-gamelift/openapi/amazon-gamelift-amazon-gamelift-api-openapi.yml
- filename: amazon-gamelift-container-fleet-api-openapi.yml
  format: yaml
  label: Amazon GameLift Gamelift Container Fleet API
  slug: amazon-gamelift-container-fleet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-gamelift/openapi/amazon-gamelift-container-fleet-api-openapi.yml
- filename: amazon-gamelift-container-group-definition-api-openapi.yml
  format: yaml
  label: Amazon GameLift Gamelift Container Group Definition API
  slug: amazon-gamelift-container-group-definition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-gamelift/openapi/amazon-gamelift-container-group-definition-api-openapi.yml
- filename: amazon-gamelift-operations-api-openapi.yml
  format: yaml
  label: Amazon GameLift Gamelift Operations API
  slug: amazon-gamelift-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-gamelift/openapi/amazon-gamelift-operations-api-openapi.yml
- filename: amazon-gamelift-applications-api-openapi.yml
  format: yaml
  label: Amazon GameLift Gamelift Applications API
  slug: amazon-gamelift-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-gamelift/openapi/amazon-gamelift-applications-api-openapi.yml
- filename: amazon-gamelift-streamgroups-api-openapi.yml
  format: yaml
  label: Amazon GameLift Gamelift Streamgroups API
  slug: amazon-gamelift-streamgroups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-gamelift/openapi/amazon-gamelift-streamgroups-api-openapi.yml
- filename: amazon-gamelift-streamsessions-api-openapi.yml
  format: yaml
  label: Amazon GameLift Gamelift Streamsessions API
  slug: amazon-gamelift-streamsessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-gamelift/openapi/amazon-gamelift-streamsessions-api-openapi.yml
- filename: amazon-gamelift-streamurls-api-openapi.yml
  format: yaml
  label: Amazon GameLift Gamelift Streamurls API
  slug: amazon-gamelift-streamurls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-gamelift/openapi/amazon-gamelift-streamurls-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Amazon GameLift Authentication
name_suffix: Authentication
oauth_flows: []
overview: Amazon GameLift secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Amazon GameLift
provider_slug: amazon-gamelift
scheme_count: 1
schemes:
- description: Amazon Signature authorization v4
  in: header
  name: hmac
  parameter: Authorization
  sources:
  - openapi/amazon-gamelift-openapi.yaml
  type: apiKey
slug: amazon-gamelift-authentication
source_filename: amazon-gamelift-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/amazon-gamelift-openapi.yaml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: hmac\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: Amazon Signature authorization v4\n  sources:\n  - openapi/amazon-gamelift-openapi.yaml\n"
source_yaml_url: https://artifacts.apis.io/amazon-gamelift/authentication/amazon-gamelift-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Amazon Web Services
- Cloud Computing
- Game Servers
- Gaming
- Multiplayer
- Matchmaking
- Flex Match
- FleetIQ
---
