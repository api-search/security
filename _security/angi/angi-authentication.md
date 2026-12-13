---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods for ServiceTitan vendor integrations
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Angi Authentication
name_suffix: Authentication
oauth_flows: []
overview: Angi declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Angi
provider_slug: angi
scheme_count: 3
schemes:
- evidence: Basic Authentication is a straightforward method where credentials (username and password) are encoded in a base64 string.
  header: Authorization
  location: header
  name: GlobalBasic
  type: http-basic
- evidence: ApiKey authentication involves providing a unique API key in the request header or URL parameter.
  location: header
  name: API Key
  type: apiKey
- evidence: OAuth2 offers a secure method of authorization by allowing systems to exchange credentials for an access token, which is then used to validate API calls. This method uses the *Client Credentials* flow to authenticate to the API as the ServiceTitan system.
  flows:
  - client_credentials
  name: OAuth2
  type: oauth2
slug: angi-authentication
source_filename: angi-authentication.yml
source_heading: Authentication Profile
source_url: https://help.servicetitan.com/docs/enable-multi-factor-authentication-in-enterprise-hub-1.md
source_yaml: "generated: '2026-12-07'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://help.servicetitan.com/docs/enable-multi-factor-authentication-in-enterprise-hub-1.md\nsources:\n- https://help.servicetitan.com/docs/enable-multi-factor-authentication-in-enterprise-hub-1.md\n- https://help.servicetitan.com/docs/full-procurement-integration-authentication-process.md\n- https://help.servicetitan.com/docs/manage-api-credentials-through-enterprise-hub.md\n- https://help.servicetitan.com/docs/why-does-my-vendor-integration-say-credentials-are-not-recognized.md\ndescription: Authentication methods for ServiceTitan vendor integrations\nschemes:\n- type: http-basic\n  name: GlobalBasic\n  evidence: Basic Authentication is a straightforward method where credentials (username and password) are encoded in a base64 string.\n  location: header\n  header: Authorization\n- type: apiKey\n  name: API Key\n  evidence: ApiKey authentication involves providing a unique API\
  \ key in the request header or URL parameter.\n  location: header\n- type: oauth2\n  name: OAuth2\n  evidence: OAuth2 offers a secure method of authorization by allowing systems to exchange credentials for an access token, which is then used\n    to validate API calls. This method uses the *Client Credentials* flow to authenticate to the API as the ServiceTitan system.\n  flows:\n  - client_credentials\ndocs: https://help.servicetitan.com/docs/enable-multi-factor-authentication-in-enterprise-hub-1.md\n"
source_yaml_url: https://artifacts.apis.io/angi/authentication/angi-authentication.yml
summary_line: 3 schemes
tags:
- Home Services
- Marketplace
- Leads
- Angie's List
- Home Advisor
- IaC
- Webhook
- Reviews
- Ratings
- Local Services
- Consumer
- Contractors
---
