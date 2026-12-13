---
anonymous_access: false
api_key_in: []
api_specs:
- filename: useanyfile-com-analytics-api-openapi.yml
  format: yaml
  label: AnyFile Analytics API
  slug: useanyfile-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useanyfile-com/openapi/useanyfile-com-analytics-api-openapi.yml
- filename: useanyfile-com-anyfile-rest-api-api-openapi.yml
  format: yaml
  label: AnyFile AnyFile REST API
  slug: useanyfile-com-anyfile-rest-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useanyfile-com/openapi/useanyfile-com-anyfile-rest-api-api-openapi.yml
- filename: useanyfile-com-files-api-openapi.yml
  format: yaml
  label: AnyFile Files API
  slug: useanyfile-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useanyfile-com/openapi/useanyfile-com-files-api-openapi.yml
- filename: useanyfile-com-folders-api-openapi.yml
  format: yaml
  label: AnyFile Folders API
  slug: useanyfile-com-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useanyfile-com/openapi/useanyfile-com-folders-api-openapi.yml
- filename: useanyfile-com-requests-api-openapi.yml
  format: yaml
  label: AnyFile Requests API
  slug: useanyfile-com-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useanyfile-com/openapi/useanyfile-com-requests-api-openapi.yml
- filename: useanyfile-com-shares-api-openapi.yml
  format: yaml
  label: AnyFile Shares API
  slug: useanyfile-com-shares-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useanyfile-com/openapi/useanyfile-com-shares-api-openapi.yml
auth_types: []
description: OAuth2 authentication as published in the AnyFile well‑known OAuth authorization server metadata.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: AnyFile Authentication
name_suffix: Authentication
oauth_flows: []
overview: AnyFile declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: AnyFile
provider_slug: useanyfile-com
scheme_count: 1
schemes:
- authorize_url: https://www.useanyfile.com/api/auth/oauth2/authorize
  evidence: '"authorization_endpoint":"https://www.useanyfile.com/api/auth/oauth2/authorize"'
  flows:
  - authorization_code
  - refresh_token
  name: AnyFile OAuth2
  scopes:
  - files:read
  - files:write
  - folders:read
  - folders:write
  - shares:read
  - shares:write
  - requests:read
  - requests:write
  - analytics:read
  - offline_access
  type: oauth2
slug: useanyfile-com-authentication
source_filename: useanyfile-com-authentication.yml
source_heading: Authentication Profile
source_url: https://www.useanyfile.com/.well-known/oauth-authorization-server
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.useanyfile.com/.well-known/oauth-authorization-server\nsources:\n- https://www.useanyfile.com/.well-known/oauth-authorization-server\n- https://mcp.useanyfile.com/.well-known/oauth-protected-resource\ndescription: OAuth2 authentication as published in the AnyFile well‑known OAuth authorization server metadata.\nschemes:\n- type: oauth2\n  name: AnyFile OAuth2\n  evidence: '\"authorization_endpoint\":\"https://www.useanyfile.com/api/auth/oauth2/authorize\"'\n  flows:\n  - authorization_code\n  - refresh_token\n  authorize_url: https://www.useanyfile.com/api/auth/oauth2/authorize\n  scopes:\n  - files:read\n  - files:write\n  - folders:read\n  - folders:write\n  - shares:read\n  - shares:write\n  - requests:read\n  - requests:write\n  - analytics:read\n  - offline_access\ndocs: https://www.useanyfile.com/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/useanyfile-com/authentication/useanyfile-com-authentication.yml
summary_line: 1 scheme
tags:
- File Sharing
- Cloud Storage
- MCP
- Software-as-a-Service
---
