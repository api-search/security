---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Lion Pose Authentication
name_suffix: Authentication
oauth_flows: []
overview: Lion Pose declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Lion Pose
provider_slug: lion-pose
scheme_count: 3
schemes:
- description: The UCP MCP endpoint answered initialize and tools/list with no credentials (examples/lion-pose-ucp-mcp-tools-list.json, 2026-12-23). Every tool's input schema requires meta.ucp-agent.profile, an agent profile URI for UCP discovery, which identifies the calling agent but is not a credential.
  evidence: examples/lion-pose-ucp-mcp-tools-list.json
  name: anonymous-mcp
  type: none
- description: 'llms.txt states: "Server-to-server requests and hosted or remote browsers must use Web Bot Auth (https://shopify.dev/docs/api/storefront#identifying-bots-with-web-bot-auth) and follow the service''s authentication requirements." Web Bot Auth is Shopify''s agent-identification scheme. Lion Pose does not document it further itself.'
  evidence: https://lionpose.com/llms.txt
  name: web-bot-auth
  type: http-message-signatures
- description: llms.txt says agents can "Connect their Shop account for personalized discovery and accelerated checkout with saved details" through the Shop skill (https://shop.com/SKILL.md). Shopify runs this, not Lion Pose.
  evidence: https://lionpose.com/llms.txt
  name: shop-account
  type: delegated-buyer-account
slug: lion-pose-authentication
source_filename: lion-pose-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://lionpose.com/llms.txt\ndocs: https://lionpose.com/llms.txt\nname: Lion Pose authentication\nschemes:\n- name: anonymous-mcp\n  type: none\n  description: The UCP MCP endpoint answered initialize and tools/list with no credentials (examples/lion-pose-ucp-mcp-tools-list.json, 2026-12-23). Every tool's input schema requires meta.ucp-agent.profile, an agent profile URI for UCP discovery, which identifies the calling agent but is not a credential.\n  evidence: examples/lion-pose-ucp-mcp-tools-list.json\n- name: web-bot-auth\n  type: http-message-signatures\n  description: 'llms.txt states: \"Server-to-server requests and hosted or remote browsers must use Web Bot Auth (https://shopify.dev/docs/api/storefront#identifying-bots-with-web-bot-auth) and follow the service''s authentication requirements.\" Web Bot Auth is Shopify''s agent-identification scheme. Lion Pose does not document it further itself.'\n  evidence: https://lionpose.com/llms.txt\n\
  - name: shop-account\n  type: delegated-buyer-account\n  description: llms.txt says agents can \"Connect their Shop account for personalized discovery and accelerated checkout with saved details\" through the Shop skill (https://shop.com/SKILL.md). Shopify runs this, not Lion Pose.\n  evidence: https://lionpose.com/llms.txt\nnote: Lion Pose publishes no developer API or credential scheme of its own. The only agent surface is the Shopify-operated UCP MCP server. The authentication, token and account endpoints were not called.\n"
source_yaml_url: https://artifacts.apis.io/lion-pose/authentication/lion-pose-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Skincare
- Beauty
- Consumer Products
- E-Commerce
- Dermatology
- Y Combinator
---
