---
anonymous_access: false
api_key_in: []
api_specs:
- filename: arena-club-openapi-generated.yml
  format: yaml
  label: Arena Club API
  slug: arena-club-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena-club/openapi/_ae-authored/arena-club-openapi-generated.yml
auth_types: []
description: Authentication schemes documented for Zendesk Messaging API and Webhooks.
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Arena Club Authentication
name_suffix: Authentication
oauth_flows: []
overview: Arena Club declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Arena Club
provider_slug: arena-club
scheme_count: 4
schemes:
- evidence: To authenticate using basic authentication, your key id should be supplied as the user name, and key secret as the password. The credentials are passed through the HTTP `Authorization` header.
  header: Authorization
  how_to_obtain: Generate an API key in Admin Center (app‑scoped or integration‑scoped).
  location: header
  name: Basic authentication (Messaging API)
  type: http-basic
- evidence: API key authentication uses a name and key value in a header.
  header: HEADER_NAME
  how_to_obtain: Specify the header name and value in the webhook `authentication` property when creating the webhook.
  location: header
  name: API key authentication (Webhooks)
  type: apiKey
- evidence: Basic authentication uses a username and password.
  how_to_obtain: Provide username and password in the webhook `authentication` property.
  location: header
  name: Basic authentication (Webhooks)
  type: http-basic
- evidence: Bearer authentication is an HTTP authentication scheme commonly referred to as token authentication.
  how_to_obtain: Provide the token in the webhook `authentication` property.
  location: header
  name: Bearer authentication (Webhooks)
  type: http-bearer
slug: arena-club-authentication
source_filename: arena-club-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.zendesk.com/documentation/conversations/getting-started/api-authentication.md
source_yaml: "generated: '2026-12-07'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.zendesk.com/documentation/conversations/getting-started/api-authentication.md\nsources:\n- https://developer.zendesk.com/documentation/conversations/getting-started/api-authentication.md\n- https://developer.zendesk.com/documentation/webhooks/webhook-security-and-authentication.md\n- https://developer.zendesk.com/documentation/apps/app-developer-guide/managing-global-oauth-clients-and-app-associations.md\n- https://developer.zendesk.com/documentation/apps/build-an-app/adding-third-party-oauth-to-a-support-app.md\ndescription: Authentication schemes documented for Zendesk Messaging API and Webhooks.\nschemes:\n- type: http-basic\n  name: Basic authentication (Messaging API)\n  evidence: To authenticate using basic authentication, your key id should be supplied as the user name, and key secret as the password. The credentials\n    are passed through the HTTP `Authorization`\
  \ header.\n  location: header\n  header: Authorization\n  how_to_obtain: Generate an API key in Admin Center (app‑scoped or integration‑scoped).\n- type: apiKey\n  name: API key authentication (Webhooks)\n  evidence: API key authentication uses a name and key value in a header.\n  location: header\n  header: HEADER_NAME\n  how_to_obtain: Specify the header name and value in the webhook `authentication` property when creating the webhook.\n- type: http-basic\n  name: Basic authentication (Webhooks)\n  evidence: Basic authentication uses a username and password.\n  location: header\n  how_to_obtain: Provide username and password in the webhook `authentication` property.\n- type: http-bearer\n  name: Bearer authentication (Webhooks)\n  evidence: Bearer authentication is an HTTP authentication scheme commonly referred to as token authentication.\n  location: header\n  how_to_obtain: Provide the token in the webhook `authentication` property.\ndocs: https://developer.zendesk.com/documentation/conversations/getting-started/api-authentication.md\n\
  note: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/arena-club/authentication/arena-club-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Collectibles
- Trading Cards
- Marketplace
- E-Commerce
- Sports
- Grading
- Consumer
---
