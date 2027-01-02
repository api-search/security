---
anonymous_access: false
api_key_in: []
api_specs:
- filename: roofr-openapi-generated.yml
  format: yaml
  label: Roofr API
  slug: roofr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roofr/openapi/_ae-authored/roofr-openapi-generated.yml
auth_types: []
description: Authentication methods for Zendesk Messaging API and Webhooks
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Roofr Authentication
name_suffix: Authentication
oauth_flows: []
overview: Roofr declares 5 security scheme(s) across its OpenAPI definitions.
provider_name: Roofr
provider_slug: roofr
scheme_count: 5
schemes:
- evidence: To authenticate using basic authentication, your key id should be supplied as the user name, and key secret as the password. The credentials are passed through the HTTP `Authorization` header.
  header: Authorization
  how_to_obtain: Generate an API key in Admin Center (app‑scoped or integration‑scoped).
  location: header
  name: Basic
  type: http-basic
- evidence: 'curl https://{subdomain}.zendesk.com/sc/v2/apps/{app_id}/users/{user_id} \ -H ''authorization: Bearer {your-jwt}'''
  header: Authorization
  how_to_obtain: Create a JWT signed with the API key secret (HS256) and include the appropriate `scope` claim.
  location: header
  name: Bearer
  type: http-bearer
- evidence: API key authentication uses a name and key value in a header.
  header: HEADER_NAME
  how_to_obtain: Provide the header name and value when creating the webhook.
  location: header
  name: API key
  type: apiKey
- evidence: Basic authentication uses a username and password.
  header: Authorization
  how_to_obtain: Provide the username and password when creating the webhook.
  location: header
  name: Basic
  type: http-basic
- evidence: Bearer authentication is an HTTP authentication scheme commonly referred to as token authentication.
  header: Authorization
  how_to_obtain: Provide the token value when creating the webhook.
  location: header
  name: Bearer token
  type: http-bearer
slug: roofr-authentication
source_filename: roofr-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.zendesk.com/documentation/conversations/getting-started/api-authentication.md
source_yaml: "generated: '2026-12-14'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.zendesk.com/documentation/conversations/getting-started/api-authentication.md\nsources:\n- https://developer.zendesk.com/documentation/conversations/getting-started/api-authentication.md\n- https://developer.zendesk.com/documentation/webhooks/webhook-security-and-authentication.md\n- https://developer.zendesk.com/documentation/apps/app-developer-guide/managing-global-oauth-clients-and-app-associations.md\n- https://developer.zendesk.com/documentation/apps/build-an-app/adding-third-party-oauth-to-a-support-app.md\ndescription: Authentication methods for Zendesk Messaging API and Webhooks\nschemes:\n- type: http-basic\n  name: Basic\n  evidence: To authenticate using basic authentication, your key id should be supplied as the user name, and key secret as the password. The credentials\n    are passed through the HTTP `Authorization` header.\n  location: header\n \
  \ header: Authorization\n  how_to_obtain: Generate an API key in Admin Center (app‑scoped or integration‑scoped).\n- type: http-bearer\n  name: Bearer\n  evidence: 'curl https://{subdomain}.zendesk.com/sc/v2/apps/{app_id}/users/{user_id} \\ -H ''authorization: Bearer {your-jwt}'''\n  location: header\n  header: Authorization\n  how_to_obtain: Create a JWT signed with the API key secret (HS256) and include the appropriate `scope` claim.\n- type: apiKey\n  name: API key\n  evidence: API key authentication uses a name and key value in a header.\n  location: header\n  header: HEADER_NAME\n  how_to_obtain: Provide the header name and value when creating the webhook.\n- type: http-basic\n  name: Basic\n  evidence: Basic authentication uses a username and password.\n  location: header\n  header: Authorization\n  how_to_obtain: Provide the username and password when creating the webhook.\n- type: http-bearer\n  name: Bearer token\n  evidence: Bearer authentication is an HTTP authentication scheme\
  \ commonly referred to as token authentication.\n  location: header\n  header: Authorization\n  how_to_obtain: Provide the token value when creating the webhook.\ndocs: https://developer.zendesk.com/documentation/conversations/getting-started/api-authentication.md\n"
source_yaml_url: https://artifacts.apis.io/roofr/authentication/roofr-authentication.yml
summary_line: 5 schemes
tags:
- Company
- Software-as-a-Service
- Roofing
- Construction
- CRM
- Proposals
- Payments
- Field Service Management
- Contractor Software
---
