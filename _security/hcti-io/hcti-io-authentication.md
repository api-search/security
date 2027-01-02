---
anonymous_access: false
api_key_in: []
api_specs:
- filename: hcti-io-api-keys-api-openapi.yml
  format: yaml
  label: HTML/CSS to Image API Keys API
  slug: hcti-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hcti-io/openapi/hcti-io-api-keys-api-openapi.yml
- filename: hcti-io-asset-library-api-openapi.yml
  format: yaml
  label: HTML/CSS to Image Asset Library API
  slug: hcti-io-asset-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hcti-io/openapi/hcti-io-asset-library-api-openapi.yml
- filename: hcti-io-feedback-api-openapi.yml
  format: yaml
  label: HTML/CSS to Image Feedback API
  slug: hcti-io-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hcti-io/openapi/hcti-io-feedback-api-openapi.yml
- filename: hcti-io-images-api-openapi.yml
  format: yaml
  label: HTML/CSS to Image Images API
  slug: hcti-io-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hcti-io/openapi/hcti-io-images-api-openapi.yml
- filename: hcti-io-og-configs-api-openapi.yml
  format: yaml
  label: HTML/CSS to Image OG Configs API
  slug: hcti-io-og-configs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hcti-io/openapi/hcti-io-og-configs-api-openapi.yml
- filename: hcti-io-proxies-api-openapi.yml
  format: yaml
  label: HTML/CSS to Image Proxies API
  slug: hcti-io-proxies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hcti-io/openapi/hcti-io-proxies-api-openapi.yml
- filename: hcti-io-recordings-api-openapi.yml
  format: yaml
  label: HTML/CSS to Image Recordings API
  slug: hcti-io-recordings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hcti-io/openapi/hcti-io-recordings-api-openapi.yml
- filename: hcti-io-storage-destinations-api-openapi.yml
  format: yaml
  label: HTML/CSS to Image Storage Destinations API
  slug: hcti-io-storage-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hcti-io/openapi/hcti-io-storage-destinations-api-openapi.yml
- filename: hcti-io-templates-api-openapi.yml
  format: yaml
  label: HTML/CSS to Image Templates API
  slug: hcti-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hcti-io/openapi/hcti-io-templates-api-openapi.yml
- filename: hcti-io-usage-api-openapi.yml
  format: yaml
  label: HTML/CSS to Image Usage API
  slug: hcti-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hcti-io/openapi/hcti-io-usage-api-openapi.yml
- filename: hcti-io-webhooks-api-openapi.yml
  format: yaml
  label: HTML/CSS to Image Webhooks API
  slug: hcti-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hcti-io/openapi/hcti-io-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: HTML/CSS to Image Authentication
name_suffix: Authentication
oauth_flows: []
overview: HTML/CSS to Image secures its APIs with http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: HTML/CSS to Image
provider_slug: hcti-io
scheme_count: 2
schemes:
- description: 'Basic auth using API ID as username and API Key as password. Example: `Authorization: Basic {base64(api-id:api-key)}`'
  name: basic
  scheme: basic
  sources:
  - openapi/hcti-io-openapi.yml
  type: http
- authorization_endpoint: https://htmlcsstoimage.com/account/mcp_authorize
  description: MCP connections authorize through OAuth 2.0 authorization code with PKCE (S256) and Dynamic Client Registration; scopes mirror API key permissions (no API key management).
  name: mcp-oauth
  registration_endpoint: https://htmlcsstoimage.com/account/mcp_register
  sources:
  - https://htmlcsstoimage.com/.well-known/oauth-authorization-server
  - https://mcp.hcti.io/.well-known/oauth-protected-resource
  surface: https://mcp.hcti.io
  token_endpoint: https://htmlcsstoimage.com/account/mcp_token
  token_endpoint_auth_methods:
  - client_secret_post
  - client_secret_basic
  - none
  type: oauth2
slug: hcti-io-authentication
source_filename: hcti-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://docs.htmlcsstoimage.com/getting-started/using-the-api/\n- https://docs.htmlcsstoimage.com/integrations/mcp/\n- https://htmlcsstoimage.com/.well-known/oauth-authorization-server\nsummary:\n  types:\n  - http\nschemes:\n- name: basic\n  type: http\n  scheme: basic\n  description: 'Basic auth using API ID as username and API Key as password. Example: `Authorization: Basic {base64(api-id:api-key)}`'\n  sources:\n  - openapi/hcti-io-openapi.yml\n- name: mcp-oauth\n  type: oauth2\n  surface: https://mcp.hcti.io\n  description: MCP connections authorize through OAuth 2.0 authorization code with PKCE (S256) and Dynamic Client Registration; scopes mirror API key permissions (no API key management).\n  authorization_endpoint: https://htmlcsstoimage.com/account/mcp_authorize\n  token_endpoint: https://htmlcsstoimage.com/account/mcp_token\n  registration_endpoint: https://htmlcsstoimage.com/account/mcp_register\n  token_endpoint_auth_methods:\n\
  \  - client_secret_post\n  - client_secret_basic\n  - none\n  sources:\n  - https://htmlcsstoimage.com/.well-known/oauth-authorization-server\n  - https://mcp.hcti.io/.well-known/oauth-protected-resource\ndocs: https://docs.htmlcsstoimage.com/getting-started/using-the-api/\nnotes:\n- 'REST: HTTP Basic with API ID as username and API key as password; API keys carry scoped permissions (403 names the missing permission).'\n- Signed create-and-render URLs (GET /v1/image/create-and-render/{api_id}/{token}/{format}) use an HMAC SHA-256 token instead of Basic auth.\n"
source_yaml_url: https://artifacts.apis.io/hcti-io/authentication/hcti-io-authentication.yml
summary_line: http · 2 schemes
tags:
- Company
- HTML to Image
- Screenshots
- PDF Generation
- Image Generation
- Open Graph Images
- Screen Recording
- MCP
- Webhook
- Templates
---
