---
anonymous_access: false
api_key_in:
- query
api_specs:
- filename: gugudata-io-ai-api-openapi.yml
  format: yaml
  label: GuGuData AI API
  slug: gugudata-io-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gugudata-io/openapi/gugudata-io-ai-api-openapi.yml
- filename: gugudata-io-document-api-openapi.yml
  format: yaml
  label: GuGuData Document API
  slug: gugudata-io-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gugudata-io/openapi/gugudata-io-document-api-openapi.yml
- filename: gugudata-io-education-api-openapi.yml
  format: yaml
  label: GuGuData Education API
  slug: gugudata-io-education-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gugudata-io/openapi/gugudata-io-education-api-openapi.yml
- filename: gugudata-io-finance-api-openapi.yml
  format: yaml
  label: GuGuData Finance API
  slug: gugudata-io-finance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gugudata-io/openapi/gugudata-io-finance-api-openapi.yml
- filename: gugudata-io-imagerecognition-api-openapi.yml
  format: yaml
  label: GuGuData Imagerecognition API
  slug: gugudata-io-imagerecognition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gugudata-io/openapi/gugudata-io-imagerecognition-api-openapi.yml
- filename: gugudata-io-location-api-openapi.yml
  format: yaml
  label: GuGuData Location API
  slug: gugudata-io-location-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gugudata-io/openapi/gugudata-io-location-api-openapi.yml
- filename: gugudata-io-qrcode-barcode-api-openapi.yml
  format: yaml
  label: GuGuData Qrcode Barcode API
  slug: gugudata-io-qrcode-barcode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gugudata-io/openapi/gugudata-io-qrcode-barcode-api-openapi.yml
- filename: gugudata-io-text-api-openapi.yml
  format: yaml
  label: GuGuData Text API
  slug: gugudata-io-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gugudata-io/openapi/gugudata-io-text-api-openapi.yml
- filename: gugudata-io-websitetools-api-openapi.yml
  format: yaml
  label: GuGuData Websitetools API
  slug: gugudata-io-websitetools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gugudata-io/openapi/gugudata-io-websitetools-api-openapi.yml
auth_types:
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: GuGuData Authentication
name_suffix: Authentication
oauth_flows: []
overview: GuGuData secures its APIs with apiKey and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: GuGuData
provider_slug: gugudata-io
scheme_count: 2
schemes:
- description: Application key used for request authentication.
  in: query
  name: AppKeyAuth
  note: 'The API detail pages document appkey as a required request parameter ("API key used to authenticate the request."); the spec says it may be supplied as a query parameter, form field or multipart field. The gugudata.io homepage example instead sends it as an X-API-Key header (curl -H "X-API-Key: YOUR_APPKEY"), which the OpenAPI does not declare. Missing key: 401; recognized but not permitted: 403.'
  parameter: appkey
  sources:
  - openapi/gugudata-io-openapi.yml
  type: apiKey
- description: Remote MCP clients authorize with OAuth 2.1 + PKCE in the browser; the MCP page says "Do I need to paste an appkey into the MCP client? No."
  dynamic_client_registration: https://mcp.gugudata.io/register
  flows:
    authorizationCode:
      authorizationUrl: https://mcp.gugudata.io/authorize
      scopes:
        mcp:access: Access the GuGuData Remote MCP resource
      tokenUrl: https://mcp.gugudata.io/token
  name: RemoteMCPOAuth
  pkce: S256
  revocation: https://mcp.gugudata.io/revoke
  sources:
  - https://mcp.gugudata.io/.well-known/oauth-authorization-server
  - https://mcp.gugudata.io/.well-known/oauth-protected-resource/mcp
  - https://gugudata.io/mcp/
  surface: https://mcp.gugudata.io/mcp
  type: oauth2
slug: gugudata-io-authentication
source_filename: gugudata-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://gugudata.io/details/fetchcontent/llm.md\n- https://gugudata.io/mcp/\n- https://mcp.gugudata.io/.well-known/oauth-authorization-server\n- openapi/gugudata-io-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - oauth2\n  api_key_in:\n  - query\nschemes:\n- name: AppKeyAuth\n  type: apiKey\n  in: query\n  parameter: appkey\n  description: Application key used for request authentication.\n  sources:\n  - openapi/gugudata-io-openapi.yml\n  note: 'The API detail pages document appkey as a required request parameter (\"API key used to authenticate the request.\"); the spec says it may be supplied as a\n    query parameter, form field or multipart field. The gugudata.io homepage example instead sends it as an X-API-Key header (curl -H \"X-API-Key: YOUR_APPKEY\"), which\n    the OpenAPI does not declare. Missing key: 401; recognized but not permitted: 403.'\n- name: RemoteMCPOAuth\n  type: oauth2\n  surface: https://mcp.gugudata.io/mcp\n\
  \  flows:\n    authorizationCode:\n      authorizationUrl: https://mcp.gugudata.io/authorize\n      tokenUrl: https://mcp.gugudata.io/token\n      scopes:\n        mcp:access: Access the GuGuData Remote MCP resource\n  pkce: S256\n  dynamic_client_registration: https://mcp.gugudata.io/register\n  revocation: https://mcp.gugudata.io/revoke\n  description: Remote MCP clients authorize with OAuth 2.1 + PKCE in the browser; the MCP page says \"Do I need to paste an appkey into the MCP client? No.\"\n  sources:\n  - https://mcp.gugudata.io/.well-known/oauth-authorization-server\n  - https://mcp.gugudata.io/.well-known/oauth-protected-resource/mcp\n  - https://gugudata.io/mcp/\ndocs: https://gugudata.io/details/fetchcontent/llm.md\n"
source_yaml_url: https://artifacts.apis.io/gugudata-io/authentication/gugudata-io-authentication.yml
summary_line: apiKey/oauth2 · 2 schemes
tags:
- Company
- Data
- Documents
- OCR
- Web Scraping
- Financial Data
- Compliance
- MCP
- Education
---
