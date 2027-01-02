---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: temi-authentication-api-openapi.yml
  format: yaml
  label: Temi Authentication API
  slug: temi-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temi/openapi/temi-authentication-api-openapi.yml
- filename: temi-robots-api-openapi.yml
  format: yaml
  label: Temi Robots API
  slug: temi-robots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temi/openapi/temi-robots-api-openapi.yml
- filename: temi-sequence-media-api-openapi.yml
  format: yaml
  label: Temi Sequence Media API
  slug: temi-sequence-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temi/openapi/temi-sequence-media-api-openapi.yml
- filename: temi-sequences-api-openapi.yml
  format: yaml
  label: Temi Sequences API
  slug: temi-sequences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temi/openapi/temi-sequences-api-openapi.yml
- filename: temi-webhooks-api-openapi.yml
  format: yaml
  label: Temi Webhooks API
  slug: temi-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/temi/openapi/temi-webhooks-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Temi Authentication
name_suffix: Authentication
oauth_flows: []
overview: Temi secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Temi
provider_slug: temi
scheme_count: 1
schemes:
- description: Organization Access Token issued for this integration.
  in: header
  name: ApiKeyAuth
  parameter: x-api-key
  sources:
  - openapi/temi-openapi.yml
  type: apiKey
slug: temi-authentication
source_filename: temi-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://openapi-docs.robotemi.com/temi-partner.openapi.yaml\n- openapi/temi-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: Organization Access Token issued for this integration.\n  sources:\n  - openapi/temi-openapi.yml\ndocs: https://openapi-docs.robotemi.com/\ncredential:\n  name: Organization Access Token (OAT)\n  scoped: true\n  robot_scope:\n  - all\n  - selected\n  verify_operation: verifyToken\n  note: Each endpoint requires the scope noted in its description; GET /verify returns\n    organizationId, tokenId, scopes, robotScope and serialNumbers. OpenAPI control\n    requires a PRO (or PRO free-trial) robot. Webhooks belong to the token that created\n    them and stop when it is revoked or expires.\ntoken_scopes:\n- scope: read:org:info\n  operations:\n  - listRobots\n- scope: read:robot:status\n\
  \  operations:\n  - getRobotStatus\n- scope: read:robot:locations\n  operations:\n  - listRobotLocations\n- scope: read:robot:contact\n  operations:\n  - listRobotContacts\n- scope: action:robot:sequence\n  operations:\n  - validateSequence\n  - playSequence\n  - stopSequence\n- scope: read:sequence:media\n  operations:\n  - listSequenceMediaRuns\n  - getSequenceMediaTimeline\n  - signSequenceMediaUrls\n- scope: delete:sequence:media\n  operations:\n  - deleteSequenceMedia\n- scope: manage:org:webhooks\n  operations:\n  - createWebhook\n  - listWebhooks\n  - getWebhook\n  - deleteWebhook\n  - rotateWebhookSecret\n"
source_yaml_url: https://artifacts.apis.io/temi/authentication/temi-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Robotics
- Service Robots
- Healthcare
- Hospitality
- Android SDK
- Autonomous Navigation
- Telepresence
---
