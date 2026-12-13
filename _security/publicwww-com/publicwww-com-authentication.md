---
anonymous_access: false
api_key_in: []
api_specs:
- filename: publicwww-com-account-api-openapi.yml
  format: yaml
  label: PublicWWW Account API
  slug: publicwww-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publicwww-com/openapi/publicwww-com-account-api-openapi.yml
- filename: publicwww-com-clusters-api-openapi.yml
  format: yaml
  label: PublicWWW Clusters API
  slug: publicwww-com-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publicwww-com/openapi/publicwww-com-clusters-api-openapi.yml
- filename: publicwww-com-search-api-openapi.yml
  format: yaml
  label: PublicWWW Search API
  slug: publicwww-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publicwww-com/openapi/publicwww-com-search-api-openapi.yml
auth_types: []
description: Authentication methods for PublicWWW API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: PublicWWW Authentication
name_suffix: Authentication
oauth_flows: []
overview: PublicWWW declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: PublicWWW
provider_slug: publicwww-com
scheme_count: 2
schemes:
- evidence: 'Authorization: Bearer <your api key>'
  header: Authorization
  how_to_obtain: Tokens are issued on your profile page (https://publicwww.com/profile/api) – up to ten per account, each revocable on its own.
  location: header
  name: API Key
  type: http-bearer
- authorize_url: https://publicwww.com/oauth/authorize
  evidence: An application can also get one for you through OAuth 2.1.
  flows:
  - authorization_code
  header: Authorization
  how_to_obtain: The application redirects the user to the authorization endpoint, the user authorizes, and the app exchanges the code at the token endpoint (https://publicwww.com/oauth/token) to receive an access token.
  location: header
  name: OAuth 2.1
  scopes:
  - mcp
  type: oauth2
slug: publicwww-com-authentication
source_filename: publicwww-com-authentication.yml
source_heading: Authentication Profile
source_url: https://publicwww.com/docs/api/authentication/index.md
source_yaml: "generated: '2026-11-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://publicwww.com/docs/api/authentication/index.md\nsources:\n- https://publicwww.com/docs/api/authentication/index.md\n- https://publicwww.com/docs/api/authentication\n- https://publicwww.com/docs/mcp/claude\n- https://publicwww.com/docs/mcp/chatgpt\ndescription: Authentication methods for PublicWWW API\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: 'Authorization: Bearer <your api key>'\n  location: header\n  header: Authorization\n  how_to_obtain: Tokens are issued on your profile page (https://publicwww.com/profile/api) – up to ten per account, each revocable on its own.\n- type: oauth2\n  name: OAuth 2.1\n  evidence: An application can also get one for you through OAuth 2.1.\n  location: header\n  header: Authorization\n  flows:\n  - authorization_code\n  authorize_url: https://publicwww.com/oauth/authorize\n  scopes:\n  - mcp\n  how_to_obtain: The application\
  \ redirects the user to the authorization endpoint, the user authorizes, and the app exchanges the code at the\n    token endpoint (https://publicwww.com/oauth/token) to receive an access token.\ndocs: https://publicwww.com/docs/api/authentication/index.md\n"
source_yaml_url: https://artifacts.apis.io/publicwww-com/authentication/publicwww-com-authentication.yml
summary_line: 2 schemes
tags:
- Source Code Search
- Web Search Engine
- Digital Marketing Research
- Affiliate Marketing
- AI Assistant
---
