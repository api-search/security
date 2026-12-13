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
description: Authentication methods documented for Zendesk Messaging API and Webhooks.
kind: authentication
layout: security
mechanism_count: 5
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
  name: Basic authentication
  type: http-basic
- evidence: 'The messaging API supports two authentication types: basic authentication and bearer tokens (via JWT).'
  header: Authorization
  how_to_obtain: Create a JWT signed with the API key secret; see the JWT signing steps in the documentation.
  location: header
  name: JWT bearer token
  type: http-bearer
- evidence: API key authentication uses a name and key value in a header.
  header: HEADER_NAME
  how_to_obtain: Specify the header name and value when creating the webhook via the `authentication` property.
  location: header
  name: API key authentication (webhook)
  type: apiKey
- evidence: Basic authentication uses a username and password.
  header: Authorization
  how_to_obtain: Provide username and password in the webhook `authentication` property.
  location: header
  name: Basic authentication (webhook)
  type: http-basic
- evidence: Bearer authentication is an HTTP authentication scheme commonly referred to as token authentication.
  header: Authorization
  how_to_obtain: Provide the token string in the webhook `authentication` property.
  location: header
  name: Bearer token authentication (webhook)
  type: http-bearer
slug: roofr-authentication
source_filename: roofr-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.zendesk.com/documentation/conversations/getting-started/api-authentication.md
source_yaml: "generated: '2026-12-10'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.zendesk.com/documentation/conversations/getting-started/api-authentication.md\nsources:\n- https://developer.zendesk.com/documentation/conversations/getting-started/api-authentication.md\n- https://developer.zendesk.com/documentation/webhooks/webhook-security-and-authentication.md\n- https://developer.zendesk.com/documentation/apps/app-developer-guide/managing-global-oauth-clients-and-app-associations.md\n- https://developer.zendesk.com/documentation/apps/build-an-app/adding-third-party-oauth-to-a-support-app.md\ndescription: Authentication methods documented for Zendesk Messaging API and Webhooks.\nschemes:\n- type: http-basic\n  name: Basic authentication\n  evidence: To authenticate using basic authentication, your key id should be supplied as the user name, and key secret as the password. The credentials\n    are passed through the HTTP `Authorization` header.\n\
  \  location: header\n  header: Authorization\n  how_to_obtain: Generate an API key in Admin Center (app‑scoped or integration‑scoped).\n- type: http-bearer\n  name: JWT bearer token\n  evidence: 'The messaging API supports two authentication types: basic authentication and bearer tokens (via JWT).'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a JWT signed with the API key secret; see the JWT signing steps in the documentation.\n- type: apiKey\n  name: API key authentication (webhook)\n  evidence: API key authentication uses a name and key value in a header.\n  location: header\n  header: HEADER_NAME\n  how_to_obtain: Specify the header name and value when creating the webhook via the `authentication` property.\n- type: http-basic\n  name: Basic authentication (webhook)\n  evidence: Basic authentication uses a username and password.\n  location: header\n  header: Authorization\n  how_to_obtain: Provide username and password in the webhook `authentication` property.\n\
  - type: http-bearer\n  name: Bearer token authentication (webhook)\n  evidence: Bearer authentication is an HTTP authentication scheme commonly referred to as token authentication.\n  location: header\n  header: Authorization\n  how_to_obtain: Provide the token string in the webhook `authentication` property.\ndocs: https://developer.zendesk.com/documentation/conversations/getting-started/api-authentication.md\n"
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
