---
anonymous_access: false
api_key_in: []
api_specs:
- filename: triorb-collab-api-openapi.yml
  format: yaml
  label: TriOrb Collab API
  slug: triorb-collab-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triorb/openapi/triorb-collab-api-openapi.yml
- filename: triorb-control-api-openapi.yml
  format: yaml
  label: TriOrb Control API
  slug: triorb-control-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triorb/openapi/triorb-control-api-openapi.yml
- filename: triorb-navigation-api-openapi.yml
  format: yaml
  label: TriOrb Navigation API
  slug: triorb-navigation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triorb/openapi/triorb-navigation-api-openapi.yml
- filename: triorb-status-api-openapi.yml
  format: yaml
  label: TriOrb Status API
  slug: triorb-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triorb/openapi/triorb-status-api-openapi.yml
- filename: triorb-system-api-openapi.yml
  format: yaml
  label: TriOrb System API
  slug: triorb-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triorb/openapi/triorb-system-api-openapi.yml
- filename: triorb-vslam-api-openapi.yml
  format: yaml
  label: TriOrb Vslam API
  slug: triorb-vslam-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triorb/openapi/triorb-vslam-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: TriOrb Authentication
name_suffix: Authentication
oauth_flows: []
overview: TriOrb declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: TriOrb
provider_slug: triorb
scheme_count: 1
schemes:
- applies_to: TriOrb Assistant MCP server (https://mcp.triorb-cloud.com/mcp)
  description: The setup guide says to select "OAuth 2.0" as the connection method in Claude; login is via an Amazon Cognito screen. OAuth is required only for continuous feedback/inquiry sending; public knowledge-base search, support-channel listing and one-time anonymous feedback need no authentication.
  evidence_url: https://mcp.triorb-cloud.com/docs/setup-guide
  identity_provider: Amazon Cognito (email or Google account login)
  name: mcp-oauth2
  type: oauth2
slug: triorb-authentication
source_filename: triorb-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://mcp.triorb-cloud.com/docs/setup-guide\ndocs: https://triorb-inc.github.io/TriOrb-AMR-Documents/v1.2.4/en/packages/webapi.html\nname: TriOrb authentication\nschemes:\n- name: mcp-oauth2\n  type: oauth2\n  applies_to: TriOrb Assistant MCP server (https://mcp.triorb-cloud.com/mcp)\n  identity_provider: Amazon Cognito (email or Google account login)\n  description: The setup guide says to select \"OAuth 2.0\" as the connection method in Claude; login is via an Amazon Cognito screen. OAuth is required only for continuous feedback/inquiry sending; public knowledge-base search, support-channel listing and one-time anonymous feedback need no authentication.\n  evidence_url: https://mcp.triorb-cloud.com/docs/setup-guide\nrest_api:\n  declared_security: none\n  note: The on-robot Robot Controller REST API (http://<AMR IP>:8080) declares no securitySchemes in its OpenAPI, and the REST API docs page describes no authentication;\
  \ it is reached on the robot's local network. The TriOrb-n8n-Sequencer README says only \"APIの認証やエンドポイントは、AMRコントローラ側の設定に合わせて変更してください\" (adjust API auth and endpoints to the AMR controller's settings).\n  evidence_url: https://triorb-inc.github.io/TriOrb-AMR-Documents/v1.2.4/en/packages/webapi.html\n"
source_yaml_url: https://artifacts.apis.io/triorb/authentication/triorb-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Robotics
- Autonomous Mobile Robots
- Omnidirectional Mobility
- Manufacturing
- Factory Automation
- ROS 2
- Physical AI
- Japan
---
