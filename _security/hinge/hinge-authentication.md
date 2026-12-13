---
anonymous_access: false
api_key_in: []
api_specs:
- filename: hinge-openapi-generated.yml
  format: yaml
  label: Hinge API
  slug: hinge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hinge/openapi/_ae-authored/hinge-openapi-generated.yml
auth_types: []
description: Authentication methods for Zendesk Messaging API and Zendesk Webhooks as documented.
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Hinge Authentication
name_suffix: Authentication
oauth_flows: []
overview: Hinge declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Hinge
provider_slug: hinge
scheme_count: 4
schemes:
- evidence: To authenticate using basic authentication, your key id should be supplied as the user name, and key secret as the password. The credentials are passed through the HTTP `Authorization` header.
  header: Authorization
  how_to_obtain: Generate an API key in Admin Center (app‑scoped or integration‑scoped keys).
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
  header: Authorization
  how_to_obtain: Provide username and password in the webhook `authentication` property when creating the webhook.
  location: header
  name: Basic authentication (Webhooks)
  type: http-basic
- evidence: Bearer authentication is an HTTP authentication scheme commonly referred to as token authentication.
  header: Authorization
  how_to_obtain: Provide the token in the webhook `authentication` property when creating the webhook.
  location: header
  name: Bearer token authentication (Webhooks)
  type: http-bearer
slug: hinge-authentication
source_filename: hinge-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.zendesk.com/documentation/conversations/getting-started/api-authentication.md
source_yaml: "generated: '2026-12-10'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.zendesk.com/documentation/conversations/getting-started/api-authentication.md\nsources:\n- https://developer.zendesk.com/documentation/conversations/getting-started/api-authentication.md\n- https://developer.zendesk.com/documentation/webhooks/webhook-security-and-authentication.md\n- https://developer.zendesk.com/documentation/apps/app-developer-guide/managing-global-oauth-clients-and-app-associations.md\n- https://developer.zendesk.com/documentation/apps/build-an-app/adding-third-party-oauth-to-a-support-app.md\ndescription: Authentication methods for Zendesk Messaging API and Zendesk Webhooks as documented.\nschemes:\n- type: http-basic\n  name: Basic authentication (Messaging API)\n  evidence: To authenticate using basic authentication, your key id should be supplied as the user name, and key secret as the password. The credentials\n    are passed through the\
  \ HTTP `Authorization` header.\n  location: header\n  header: Authorization\n  how_to_obtain: Generate an API key in Admin Center (app‑scoped or integration‑scoped keys).\n- type: apiKey\n  name: API key authentication (Webhooks)\n  evidence: API key authentication uses a name and key value in a header.\n  location: header\n  header: HEADER_NAME\n  how_to_obtain: Specify the header name and value in the webhook `authentication` property when creating the webhook.\n- type: http-basic\n  name: Basic authentication (Webhooks)\n  evidence: Basic authentication uses a username and password.\n  location: header\n  header: Authorization\n  how_to_obtain: Provide username and password in the webhook `authentication` property when creating the webhook.\n- type: http-bearer\n  name: Bearer token authentication (Webhooks)\n  evidence: Bearer authentication is an HTTP authentication scheme commonly referred to as token authentication.\n  location: header\n  header: Authorization\n  how_to_obtain:\
  \ Provide the token in the webhook `authentication` property when creating the webhook.\ndocs: https://developer.zendesk.com/documentation/conversations/getting-started/api-authentication.md\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/hinge/authentication/hinge-authentication.yml
summary_line: 4 schemes
tags:
- Dating
- Relationships
- Consumer App
- Mobile
- Match Group
- Social
---
