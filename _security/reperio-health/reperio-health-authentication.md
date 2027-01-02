---
anonymous_access: false
api_key_in: []
api_specs:
- filename: reperio-health-openapi-generated.yml
  format: yaml
  label: Reperio Health API
  slug: reperio-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reperio-health/openapi/_ae-authored/reperio-health-openapi-generated.yml
auth_types: []
description: Authentication methods for Zendesk Messaging API and Zendesk Webhooks
kind: authentication
layout: security
mechanism_count: 5
method: searched
name: Reperio Health Authentication
name_suffix: Authentication
oauth_flows: []
overview: Reperio Health declares 5 security scheme(s) across its OpenAPI definitions.
provider_name: Reperio Health
provider_slug: reperio-health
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
  how_to_obtain: Specify the header name and value in the webhook `authentication` property when creating the webhook.
  location: header
  name: API key authentication (webhook)
  type: apiKey
- evidence: Basic authentication uses a username and password.
  how_to_obtain: Provide username and password in the webhook `authentication` property when creating the webhook.
  location: header
  name: Basic authentication (webhook)
  type: http-basic
- evidence: Bearer authentication is an HTTP authentication scheme commonly referred to as token authentication.
  how_to_obtain: Provide the token in the webhook `authentication` property when creating the webhook.
  location: header
  name: Bearer token authentication (webhook)
  type: http-bearer
slug: reperio-health-authentication
source_filename: reperio-health-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.zendesk.com/documentation/conversations/getting-started/api-authentication.md
source_yaml: "generated: '2026-12-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.zendesk.com/documentation/conversations/getting-started/api-authentication.md\nsources:\n- https://developer.zendesk.com/documentation/conversations/getting-started/api-authentication.md\n- https://developer.zendesk.com/documentation/webhooks/webhook-security-and-authentication.md\n- https://developer.zendesk.com/documentation/apps/app-developer-guide/managing-global-oauth-clients-and-app-associations.md\n- https://developer.zendesk.com/documentation/apps/build-an-app/adding-third-party-oauth-to-a-support-app.md\ndescription: Authentication methods for Zendesk Messaging API and Zendesk Webhooks\nschemes:\n- type: http-basic\n  name: Basic authentication\n  evidence: To authenticate using basic authentication, your key id should be supplied as the user name, and key secret as the password. The credentials\n    are passed through the HTTP `Authorization` header.\n\
  \  location: header\n  header: Authorization\n  how_to_obtain: Generate an API key in Admin Center (app‑scoped or integration‑scoped).\n- type: http-bearer\n  name: JWT bearer token\n  evidence: 'The messaging API supports two authentication types: basic authentication and bearer tokens (via JWT).'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a JWT signed with the API key secret; see the JWT signing steps in the documentation.\n- type: apiKey\n  name: API key authentication (webhook)\n  evidence: API key authentication uses a name and key value in a header.\n  location: header\n  how_to_obtain: Specify the header name and value in the webhook `authentication` property when creating the webhook.\n- type: http-basic\n  name: Basic authentication (webhook)\n  evidence: Basic authentication uses a username and password.\n  location: header\n  how_to_obtain: Provide username and password in the webhook `authentication` property when creating the webhook.\n- type: http-bearer\n\
  \  name: Bearer token authentication (webhook)\n  evidence: Bearer authentication is an HTTP authentication scheme commonly referred to as token authentication.\n  location: header\n  how_to_obtain: Provide the token in the webhook `authentication` property when creating the webhook.\ndocs: https://developer.zendesk.com/documentation/conversations/getting-started/api-authentication.md\n"
source_yaml_url: https://artifacts.apis.io/reperio-health/authentication/reperio-health-authentication.yml
summary_line: 5 schemes
tags:
- Healthcare
- Technology
- At-Home Care
- Medical Services
- Reperio Care
---
