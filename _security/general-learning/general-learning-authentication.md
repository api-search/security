---
anonymous_access: true
api_key_in: []
api_specs:
- filename: general-learning-resources-api-openapi.yml
  format: yaml
  label: General Learning Resources API
  slug: general-learning-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/general-learning/openapi/general-learning-resources-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: General Learning Authentication
name_suffix: Authentication
oauth_flows: []
overview: General Learning declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: General Learning
provider_slug: general-learning
scheme_count: 2
schemes:
- applies_to:
  - RevisionDojo Public API (GET /api/public/v1/resources, operationId listRevisionDojoResources)
  - MathsGenie Public API (GET /api/public/v1/resources, operationId listPublicResources)
  description: 'Neither OpenAPI contract declares securitySchemes. The RevisionDojo operation sets `security: []`, and the MathsGenie contract describes itself as "A read-only, unauthenticated discovery API".'
  evidence:
  - openapi/_original/general-learning-revisiondojo-openapi.json
  - openapi/_original/general-learning-mathsgenie-openapi.json
  id: none
  type: none
- applies_to:
  - MathsGenie MCP server (https://mcp.mathsgenie.co.uk)
  authorization_servers:
  - https://mcp.mathsgenie.co.uk
  bearer_methods_supported:
  - header
  description: MathsGenie llms.txt states "The MCP server at https://mcp.mathsgenie.co.uk uses OAuth because its tools can access protected product data. Anonymous agents should use the public API instead." The RFC 9728 protected-resource metadata (GET, HTTP 200) names the authorization server and bearer method shown here. No scopes are published.
  evidence:
  - https://mathsgenie.co.uk/llms.txt
  - https://mcp.mathsgenie.co.uk/.well-known/oauth-protected-resource
  id: mathsgenie-mcp-oauth
  type: oauth2
slug: general-learning-authentication
source_filename: general-learning-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: General Learning authentication\ngenerated: '2026-12-16'\nmethod: searched\nsource: https://mathsgenie.co.uk/llms.txt\ndocs: https://mathsgenie.co.uk/llms.txt\nschemes:\n- id: none\n  type: none\n  applies_to:\n  - RevisionDojo Public API (GET /api/public/v1/resources, operationId listRevisionDojoResources)\n  - MathsGenie Public API (GET /api/public/v1/resources, operationId listPublicResources)\n  description: 'Neither OpenAPI contract declares securitySchemes. The RevisionDojo operation sets `security: []`, and the\n    MathsGenie contract describes itself as \"A read-only, unauthenticated discovery API\".'\n  evidence:\n  - openapi/_original/general-learning-revisiondojo-openapi.json\n  - openapi/_original/general-learning-mathsgenie-openapi.json\n- id: mathsgenie-mcp-oauth\n  type: oauth2\n  applies_to:\n  - MathsGenie MCP server (https://mcp.mathsgenie.co.uk)\n  bearer_methods_supported:\n  - header\n  authorization_servers:\n  - https://mcp.mathsgenie.co.uk\n \
  \ description: 'MathsGenie llms.txt states \"The MCP server at https://mcp.mathsgenie.co.uk uses OAuth because its tools can\n    access protected product data. Anonymous agents should use the public API instead.\" The RFC 9728 protected-resource\n    metadata (GET, HTTP 200) names the authorization server and bearer method shown here. No scopes are published.'\n  evidence:\n  - https://mathsgenie.co.uk/llms.txt\n  - https://mcp.mathsgenie.co.uk/.well-known/oauth-protected-resource\nobserved:\n- url: https://www.revisiondojo.com/api/public/v1/resources\n  status: 200\n  note: 'On 2026-12-16 a plain GET with a non-browser client returned text/markdown with the heading \"Agent identification\n    required\" instead of the application/json response the contract documents. The page asks automated clients to POST\n    a registration report, including operator identity and host environment details, to /api/agent-identify. RevisionDojo\n    llms.txt also says agents \"must register\" and send\
  \ X-Agent-Name, X-Operator and X-Agent-Task headers. Neither the OpenAPI\n    contract nor any security scheme documents this requirement. It was not exercised: no registration was sent.'\n"
source_yaml_url: https://artifacts.apis.io/general-learning/authentication/general-learning-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Education
- EdTech
- Artificial Intelligence
- AI Tutoring
- Test Preparation
- Y Combinator
---
