---
anonymous_access: false
api_key_in: []
auth_types: []
description: 'Royal MCP supports two authentication methods: a static API key and OAuth 2.1.'
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Royal Plugins Authentication
name_suffix: Authentication
oauth_flows: []
overview: Royal Plugins declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Royal Plugins
provider_slug: royalplugins-com
scheme_count: 1
schemes:
- evidence: 'The API key goes in the HTTP Authorization header using the Bearer scheme: Authorization: Bearer <your-api-key>'
  header: Authorization
  how_to_obtain: Generate the key in WordPress admin under Royal MCP settings; click the show/copy control next to the key.
  location: header
  name: API key
  type: http-bearer
slug: royalplugins-com-authentication
source_filename: royalplugins-com-authentication.yml
source_heading: Authentication Profile
source_url: https://royalplugins.com/.well-known/oauth-authorization-server
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://royalplugins.com/.well-known/oauth-authorization-server\nsources:\n- https://royalplugins.com/.well-known/oauth-authorization-server\n- https://royalplugins.com/support/royal-mcp/api-keys/\n- https://royalplugins.com/support/royal-mcp/oauth-connector-deep-dive/\n- https://royalplugins.com/support/royal-mcp/oauth-fails-on-managed-host/\ndescription: 'Royal MCP supports two authentication methods: a static API key and OAuth 2.1.'\nschemes:\n- type: http-bearer\n  name: API key\n  evidence: 'The API key goes in the HTTP Authorization header using the Bearer scheme: Authorization: Bearer <your-api-key>'\n  location: header\n  header: Authorization\n  how_to_obtain: Generate the key in WordPress admin under Royal MCP settings; click the show/copy control next to the key.\ndocs: https://royalplugins.com/.well-known/oauth-authorization-server\nnote: 1 extracted row(s) were dropped\
  \ because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/royalplugins-com/authentication/royalplugins-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- WordPress
- Plugins
- Security
- SEO
- Performance
---
