---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods published by Siglata
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Siglata Authentication
name_suffix: Authentication
oauth_flows: []
overview: Siglata declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Siglata
provider_slug: siglata-com
scheme_count: 2
schemes:
- authorize_url: https://www.siglata.com/auth/oauth2/authorize
  evidence: authorization_endpoint":"https://www.siglata.com/auth/oauth2/authorize"
  flows:
  - authorization_code
  - refresh_token
  name: Siglata OAuth2
  scopes:
  - openid
  - profile
  - email
  - offline_access
  - office
  type: oauth2
- evidence: '"bearer_methods_supported":["header"]'
  header: Authorization
  location: header
  name: Bearer token
  type: http-bearer
slug: siglata-com-authentication
source_filename: siglata-com-authentication.yml
source_heading: Authentication Profile
source_url: https://www.siglata.com/.well-known/oauth-authorization-server
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.siglata.com/.well-known/oauth-authorization-server\nsources:\n- https://www.siglata.com/.well-known/oauth-authorization-server\n- https://www.siglata.com/.well-known/oauth-protected-resource\n- https://www.siglata.com/docs/agentes/mcp/escopos-oauth\n- https://www.siglata.com/docs/en-US/agents/mcp/oauth-scopes\ndescription: Authentication methods published by Siglata\nschemes:\n- type: oauth2\n  name: Siglata OAuth2\n  evidence: authorization_endpoint\":\"https://www.siglata.com/auth/oauth2/authorize\"\n  flows:\n  - authorization_code\n  - refresh_token\n  authorize_url: https://www.siglata.com/auth/oauth2/authorize\n  scopes:\n  - openid\n  - profile\n  - email\n  - offline_access\n  - office\n- type: http-bearer\n  name: Bearer token\n  evidence: '\"bearer_methods_supported\":[\"header\"]'\n  location: header\n  header: Authorization\ndocs: https://www.siglata.com/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/siglata-com/authentication/siglata-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Automation
- Workflows
- Inventory
- Lead Generation
---
