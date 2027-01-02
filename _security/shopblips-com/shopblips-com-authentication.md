---
anonymous_access: false
api_key_in: []
api_specs:
- filename: shopblips-com-openapi-generated.yml
  format: yaml
  label: Shopblips API
  slug: shopblips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopblips-com/openapi/_ae-authored/shopblips-com-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Shopblips Authentication
name_suffix: Authentication
oauth_flows: []
overview: Shopblips declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Shopblips
provider_slug: shopblips-com
scheme_count: 1
schemes:
- authorization_servers:
  - https://cognito-idp.us-west-2.amazonaws.com/us-west-2_5LJG1yyas
  docs_quote: 'For REST, send an OAuth access token for your Shopblips account in the Authorization: Bearer header.'
  format: 'Authorization: Bearer <access token>'
  header: Authorization
  in: header
  name: shopblipsOAuth
  protected_resource_metadata:
  - bearer_methods_supported:
    - header
    resource: https://api.shopblips.com
    status: 200
    url: https://api.shopblips.com/.well-known/oauth-protected-resource
  - note: Named in the MCP endpoint's WWW-Authenticate header (recorded by the MCP module on 2026-12-24); scopes email, openid and the MCP read scope.
    status: 200
    url: https://api.shopblips.com/v1/24-hour-list/account/oauth-protected-resource
  public_client:
    applies_to: Claude custom remote MCP connector ("Your own OAuth client")
    client_id: 72eq0g00g3lbqr07l66dm0teg0
    client_secret: none
    docs_quote: Enter the public client ID 72eq0g00g3lbqr07l66dm0teg0 and leave the secret blank.
  scopes_ref: scopes/shopblips-com-scopes.yml
  type: oauth2
slug: shopblips-com-authentication
source_filename: shopblips-com-authentication.yml
source_heading: Authentication Profile
source_url: https://shopblips.com/docs/mcp/
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://shopblips.com/docs/mcp/\ndocs: https://shopblips.com/docs/mcp/\nsources:\n- https://shopblips.com/docs/mcp/\n- https://api.shopblips.com/.well-known/oauth-protected-resource\nsummary: OAuth 2.0 bearer tokens for a Shopblips account, used by both the REST API and the hosted MCP server. The authorization server named in the protected-resource metadata is an Amazon Cognito user pool. The generated OpenAPI declares no securitySchemes, so this profile is read from the docs and the live metadata.\nschemes:\n- name: shopblipsOAuth\n  type: oauth2\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer <access token>'\n  docs_quote: 'For REST, send an OAuth access token for your Shopblips account in the Authorization: Bearer header.'\n  authorization_servers:\n  - https://cognito-idp.us-west-2.amazonaws.com/us-west-2_5LJG1yyas\n  protected_resource_metadata:\n  - url: https://api.shopblips.com/.well-known/oauth-protected-resource\n\
  \    status: 200\n    resource: https://api.shopblips.com\n    bearer_methods_supported: [header]\n  - url: https://api.shopblips.com/v1/24-hour-list/account/oauth-protected-resource\n    status: 200\n    note: Named in the MCP endpoint's WWW-Authenticate header (recorded by the MCP module on 2026-12-24); scopes email, openid and the MCP read scope.\n  public_client:\n    client_id: 72eq0g00g3lbqr07l66dm0teg0\n    client_secret: none\n    docs_quote: Enter the public client ID 72eq0g00g3lbqr07l66dm0teg0 and leave the secret blank.\n    applies_to: Claude custom remote MCP connector (\"Your own OAuth client\")\n  scopes_ref: scopes/shopblips-com-scopes.yml\naccount_requirement: Any Shopblips account can connect to the API and MCP. Sign in with the same account you use on the website.\napi_keys: none documented\nnon_interactive: No client-credentials or API-key flow is documented; access is by a user signing in over OAuth.\nunauthenticated:\n- operation: GET https://shopblips.com/public/api/hourly-sample\n\
  \  note: Free hourly sample, listed on the docs page outside the account API.\n"
source_yaml_url: https://artifacts.apis.io/shopblips-com/authentication/shopblips-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Shopify
- E-Commerce
- Lead Generation
- Sales Intelligence
- MCP
- OAuth
---
