---
anonymous_access: true
api_key_in: []
api_specs:
- filename: tryhelium-com-openapi-generated.yml
  format: yaml
  label: Helium Data Access API
  slug: data-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryhelium-com/openapi/_ae-authored/tryhelium-com-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Helium Authentication
name_suffix: Authentication
oauth_flows: []
overview: Helium declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Helium
provider_slug: tryhelium-com
scheme_count: 4
schemes:
- applies_to: Helium Data Access API (POST https://app.tryhelium.com/api/metrics-query)
  header: 'Authorization: Bearer $HELIUM_SECRET_KEY'
  name: Data Access secret key
  notes:
  - Created by organization Admins in Settings → Data Access; shown only once
  - Belongs to the organization; expires 30 days after last use; revoked keys stop working within a minute
  - 'Not the SDK API key: the API key cannot query data and the secret key does not work in the SDK'
  scheme: bearer
  type: http
- applies_to: Helium MCP Server (https://app.tryhelium.com/api/mcp)
  flows:
    authorizationCode:
      authorizationUrl: https://auth.tryhelium.com/oauth/2.1/authorize
      tokenUrl: https://auth.tryhelium.com/oauth/2.1/token
  name: Helium MCP OAuth
  notes:
  - 'No API keys to copy: the client opens the Helium login page, the user picks an organization and approves permissions'
  registration_endpoint: https://auth.tryhelium.com/oauth/2.1/register
  scopes_ref: scopes/tryhelium-com-scopes.yml
  type: oauth2
- applies_to: Helium mobile SDKs (initialize on app launch)
  name: SDK API key
  notes:
  - Used only by the SDK; cannot query Data Access
  type: apiKey
- applies_to: https://docs.tryhelium.com/mcp
  name: Docs MCP
  notes:
  - Documented as needing no login; server card authentication none
  type: none
slug: tryhelium-com-authentication
source_filename: tryhelium-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://docs.tryhelium.com/data-access/overview\n- https://docs.tryhelium.com/ai-tools/mcp\n- https://app.tryhelium.com/.well-known/oauth-authorization-server\ndocs: https://docs.tryhelium.com/data-access/overview#secret-keys\nschemes:\n- name: Data Access secret key\n  type: http\n  scheme: bearer\n  applies_to: Helium Data Access API (POST https://app.tryhelium.com/api/metrics-query)\n  header: 'Authorization: Bearer $HELIUM_SECRET_KEY'\n  notes:\n  - Created by organization Admins in Settings → Data Access; shown only once\n  - Belongs to the organization; expires 30 days after last use; revoked keys stop working within a minute\n  - 'Not the SDK API key: the API key cannot query data and the secret key does not work in the SDK'\n- name: Helium MCP OAuth\n  type: oauth2\n  applies_to: Helium MCP Server (https://app.tryhelium.com/api/mcp)\n  flows:\n    authorizationCode:\n      authorizationUrl: https://auth.tryhelium.com/oauth/2.1/authorize\n\
  \      tokenUrl: https://auth.tryhelium.com/oauth/2.1/token\n  registration_endpoint: https://auth.tryhelium.com/oauth/2.1/register\n  scopes_ref: scopes/tryhelium-com-scopes.yml\n  notes:\n  - 'No API keys to copy: the client opens the Helium login page, the user picks an organization and approves permissions'\n- name: SDK API key\n  type: apiKey\n  applies_to: Helium mobile SDKs (initialize on app launch)\n  notes:\n  - Used only by the SDK; cannot query Data Access\n- name: Docs MCP\n  type: none\n  applies_to: https://docs.tryhelium.com/mcp\n  notes:\n  - Documented as needing no login; server card authentication none\n"
source_yaml_url: https://artifacts.apis.io/tryhelium-com/authentication/tryhelium-com-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Paywalls
- Mobile App
- Subscription
- A/B Testing
- App Monetization
- In-App Purchases
- MCP
- SDK
---
