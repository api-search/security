---
anonymous_access: false
api_key_in: []
api_specs:
- filename: youth4work-com-employer-api-openapi.yml
  format: yaml
  label: Youth4work Employer API
  slug: youth4work-com-employer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/youth4work-com/openapi/youth4work-com-employer-api-openapi.yml
- filename: youth4work-com-public-api-openapi.yml
  format: yaml
  label: Youth4work Public API
  slug: youth4work-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/youth4work-com/openapi/youth4work-com-public-api-openapi.yml
- filename: youth4work-com-seeker-api-openapi.yml
  format: yaml
  label: Youth4work Seeker API
  slug: youth4work-com-seeker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/youth4work-com/openapi/youth4work-com-seeker-api-openapi.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Youth4work Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Youth4work secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Youth4work
provider_slug: youth4work-com
scheme_count: 1
schemes:
- flows:
  - authorizationUrl: https://mcp.youth4work.com/authorize
    flow: authorizationCode
    scopes: 2
    tokenUrl: https://mcp.youth4work.com/oauth/token
  name: oauth2
  sources:
  - openapi/youth4work-com-agent-api-openapi.yml
  type: oauth2
slug: youth4work-com-authentication
source_filename: youth4work-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- openapi/youth4work-com-agent-api-openapi.yml\n- https://www.youth4work.com/auth.md\n- https://mcp.youth4work.com/.well-known/oauth-authorization-server\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://mcp.youth4work.com/authorize\n    tokenUrl: https://mcp.youth4work.com/oauth/token\n    scopes: 2\n  sources:\n  - openapi/youth4work-com-agent-api-openapi.yml\ndocs: https://www.youth4work.com/auth.md\noauth:\n  version: OAuth 2.1\n  pkce: S256 required (code_challenge_methods_supported)\n  dynamic_client_registration: https://mcp.youth4work.com/oauth/register\n  client_id_metadata_document_supported: true\n  grant_types:\n  - authorization_code\n  - refresh_token\n  - urn:workos:agent-auth:grant-type:claim\n  token_endpoint_auth_methods:\n  - client_secret_basic\n  - client_secret_post\n \
  \ - none\n  - private_key_jwt\n  protected_resource_metadata: https://mcp.youth4work.com/.well-known/oauth-protected-resource/mcp\n  authorization_server_metadata: https://mcp.youth4work.com/.well-known/oauth-authorization-server\n  jwks_uri: https://mcp.youth4work.com/.well-known/jwks.json\n  token_lifetimes: 'Access tokens: 1 hour. Refresh tokens: up to 90 days (connector\n    privacy policy).'\nagent_registration:\n  spec: auth.md v0.6 service_auth\n  doc: https://www.youth4work.com/auth.md\n  note: An agent with only the user e-mail registers; the user confirms with a 6-digit\n    code on the Youth4work sign-in page. Endpoints read from the docs only, not called.\npublic_access: Public read-only tools (POST /api/v1/public/tools/{tool} and the public\n  MCP server) need no credentials; 60 requests a minute per IP.\n"
source_yaml_url: https://artifacts.apis.io/youth4work-com/authentication/youth4work-com-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Company
- Careers
- Job
- Recruiting
- Skills Assessment
- Talent
- Education
- India
- MCP
- AI Agents
---
