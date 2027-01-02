---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: PawCo Foods Authentication
name_suffix: Authentication
oauth_flows: []
overview: PawCo Foods declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: PawCo Foods
provider_slug: pawco-foods
scheme_count: 4
schemes:
- description: The UCP MCP endpoint answered tools/list without credentials.
  name: Anonymous
  type: none
- description: '"Server-to-server requests and hosted or remote browsers must use Web Bot Auth and follow the service''s authentication requirements." (llms.txt)'
  name: Web Bot Auth
  type: http-message-signatures
- description: Agent profile URI that is required in tool-call metadata.
  in: meta.ucp-agent.profile
  name: UCP agent profile
  type: identifier
- description: The UCP profile declares the dev.ucp.common.identity_linking capability. Its flows and scopes are defined by the UCP specification, not by PawCo, and were not called.
  name: Buyer identity linking
  type: oauth2 (per UCP capability)
slug: pawco-foods-authentication
source_filename: pawco-foods-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: PawCo Foods authentication\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://www.mypawco.com/llms.txt\ndocs: https://shopify.dev/docs/api/storefront#identifying-bots-with-web-bot-auth\nnote: There is no OpenAPI and no PawCo auth documentation. The UCP MCP server answered an anonymous tools/list (recorded in examples/). The llms.txt states the agent identification requirement quoted below. No credentials, token or login endpoints were called.\nschemes:\n- name: Anonymous\n  type: none\n  description: The UCP MCP endpoint answered tools/list without credentials.\n- name: Web Bot Auth\n  type: http-message-signatures\n  description: '\"Server-to-server requests and hosted or remote browsers must use Web Bot Auth and follow the service''s authentication requirements.\" (llms.txt)'\n- name: UCP agent profile\n  type: identifier\n  in: meta.ucp-agent.profile\n  description: Agent profile URI that is required in tool-call metadata.\n- name: Buyer identity linking\n\
  \  type: oauth2 (per UCP capability)\n  description: The UCP profile declares the dev.ucp.common.identity_linking capability. Its flows and scopes are defined by the UCP specification, not by PawCo, and were not called.\n"
source_yaml_url: https://artifacts.apis.io/pawco-foods/authentication/pawco-foods-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Pet Food
- Dog Food
- Plant-Based
- Direct to Consumer
- Subscription
- E-Commerce
---
