---
anonymous_access: false
api_key_in: []
api_specs:
- filename: skillsail-com-health-api-openapi.yml
  format: yaml
  label: Skillsail Health API
  slug: skillsail-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsail-com/openapi/skillsail-com-health-api-openapi.yml
- filename: skillsail-com-mcp-api-openapi.yml
  format: yaml
  label: Skillsail MCP API
  slug: skillsail-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsail-com/openapi/skillsail-com-mcp-api-openapi.yml
- filename: skillsail-com-openapi-json-api-openapi.yml
  format: yaml
  label: Skillsail Openapi.json API
  slug: skillsail-com-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsail-com/openapi/skillsail-com-openapi-json-api-openapi.yml
- filename: skillsail-com-well-known-api-openapi.yml
  format: yaml
  label: Skillsail .well Known API
  slug: skillsail-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsail-com/openapi/skillsail-com-well-known-api-openapi.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Skillsail Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Skillsail secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Skillsail
provider_slug: skillsail-com
scheme_count: 1
schemes:
- bearer_format: oauth2_access_token
  flows:
  - authorizationUrl: https://rich-lyric-91.authkit.app/oauth2/authorize
    flow: authorizationCode
    scopes: 4
    tokenUrl: https://rich-lyric-91.authkit.app/oauth2/token
  grant_types_documented:
  - authorization_code
  - urn:ietf:params:oauth:grant-type:jwt-bearer
  name: skillsailOAuth
  sources:
  - openapi/skillsail-com-openapi.yml
  type: oauth2
slug: skillsail-com-authentication
source_filename: skillsail-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: searched\nsource: https://skillsail.com/auth.md\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: skillsailOAuth\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://rich-lyric-91.authkit.app/oauth2/authorize\n    tokenUrl: https://rich-lyric-91.authkit.app/oauth2/token\n    scopes: 4\n  sources:\n  - openapi/skillsail-com-openapi.yml\n  grant_types_documented:\n  - authorization_code\n  - urn:ietf:params:oauth:grant-type:jwt-bearer\n  bearer_format: oauth2_access_token\ndocs: https://skillsail.com/auth.md\nderived_from: openapi/skillsail-com-openapi.yml\nprovider: WorkOS AuthKit (issuer https://rich-lyric-91.authkit.app)\nnotes:\n- 'Docs: ''Agent authentication is OAuth 2.0 through WorkOS AuthKit.'' Send the access_token as ''Authorization: Bearer <access_token>'' on every request to https://skillsail.com/mcp.'\n- '''Skillsail does not offer anonymous MCP access.'' The\
  \ REST discovery endpoints (/api/health, /openapi.json, /.well-known/oauth-protected-resource/mcp) are public.'\n- 'Agent registration (auth.md): WorkOS AuthKit service_auth identity with a claim ceremony (register_uri https://rich-lyric-91.authkit.app/agent/identity, claim_uri .../agent/identity/claim), then a token\n  exchange with grant_type=urn:ietf:params:oauth:grant-type:jwt-bearer and resource=https://skillsail.com/mcp. Revocation: https://rich-lyric-91.authkit.app/oauth2/revoke.'\n- 'Discovery: https://skillsail.com/.well-known/oauth-authorization-server and https://skillsail.com/.well-known/oauth-protected-resource/mcp (RFC 9728).'\nrelated_docs:\n- https://skillsail.com/docs/developers\n- https://skillsail.com/docs/api\n"
source_yaml_url: https://artifacts.apis.io/skillsail-com/authentication/skillsail-com-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Company
- E-Learning
- Artificial Intelligence
- Course Authoring
- SCORM
- Localization
- Translation
- MCP
---
