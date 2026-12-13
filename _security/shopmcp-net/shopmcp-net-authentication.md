---
anonymous_access: false
api_key_in: []
api_specs:
- filename: shopmcp-net-openapi-generated.yml
  format: yaml
  label: ShopMCP API
  slug: shopmcp-net-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopmcp-net/openapi/_ae-authored/shopmcp-net-openapi-generated.yml
auth_types: []
description: ShopMCP authenticates requests using a secret key passed as a query parameter in the generated MCP URL.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ShopMCP Authentication
name_suffix: Authentication
oauth_flows: []
overview: ShopMCP declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: ShopMCP
provider_slug: shopmcp-net
scheme_count: 1
schemes:
- evidence: Your MCP URL contains a unique secret key. Keep it private — anyone with the URL can access your store.
  how_to_obtain: Generate the MCP URL from the ShopMCP dashboard (MCP Settings → Generate MCP URL). The URL includes the secret key as the 'key' query parameter.
  location: query
  name: MCP secret key
  type: apiKey
slug: shopmcp-net-authentication
source_filename: shopmcp-net-authentication.yml
source_heading: Authentication Profile
source_url: https://www.shopmcp.net/getting-started
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.shopmcp.net/getting-started\nsources:\n- https://www.shopmcp.net/getting-started\ndescription: ShopMCP authenticates requests using a secret key passed as a query parameter in the generated MCP URL.\nschemes:\n- type: apiKey\n  name: MCP secret key\n  evidence: Your MCP URL contains a unique secret key. Keep it private — anyone with the URL can access your store.\n  location: query\n  how_to_obtain: Generate the MCP URL from the ShopMCP dashboard (MCP Settings → Generate MCP URL). The URL includes the secret key as the 'key'\n    query parameter.\nnote: No OAuth2, HTTP bearer, or other authentication methods are documented on the page.\ndocs: https://www.shopmcp.net/getting-started\n"
source_yaml_url: https://artifacts.apis.io/shopmcp-net/authentication/shopmcp-net-authentication.yml
summary_line: 1 scheme
tags:
- Shopify
- Theme Editing
- Content Management
- Inventory
- Email Campaigns
- Agency Tools
---
