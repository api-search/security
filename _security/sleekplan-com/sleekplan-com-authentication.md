---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sleekplan-com-openapi-generated.yml
  format: yaml
  label: Sleekplan API
  slug: sleekplan-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sleekplan-com/openapi/_ae-authored/sleekplan-com-openapi-generated.yml
auth_types: []
description: Authentication mechanisms supported by Sleekplan
kind: authentication
layout: security
mechanism_count: 5
method: searched
name: Sleekplan Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sleekplan declares 5 security scheme(s) across its OpenAPI definitions.
provider_name: Sleekplan
provider_slug: sleekplan-com
scheme_count: 5
schemes:
- evidence: JWT SSO Logging your users into the widget, embed, or standalone page Your server signs tokens with a private key from Settings → Developer Single Sign-On
  how_to_obtain: Generate a signed JWT on your server using the private SSO key from Settings → Developer and pass it to Sleekplan via the token field in $sleek.setUser()
  location: body
  name: JWT SSO
  type: jwt
- evidence: Include your API key in the Authorization header of every request as a Bearer token.
  header: Authorization
  how_to_obtain: Create an API key in Settings → Developer and copy it from the API section
  location: header
  name: REST API key
  type: http-bearer
- evidence: You set a ?key= GET parameter when you create the webhook
  how_to_obtain: Set a secret token when creating the webhook and include it as the 'key' query parameter in incoming requests
  location: query
  name: Webhook secret
  type: other
- evidence: You set a secret token when installing the Custom Integration
  header: X-Secret
  how_to_obtain: Provide a secret token during Custom Integration installation and send it in the X-Secret header
  location: header
  name: Canvas X-Secret
  type: other
- evidence: OAuth 2.1 Connecting AI clients (Claude, Cursor, etc.) to your workspace Issued by Sleekplan during the OAuth flow
  how_to_obtain: Obtain credentials through the Sleekplan OAuth flow (details not provided on the page)
  name: MCP OAuth
  type: oauth2
slug: sleekplan-com-authentication
source_filename: sleekplan-com-authentication.yml
source_heading: Authentication Profile
source_url: https://sleekplan.com/docs/authentication/overview
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://sleekplan.com/docs/authentication/overview\nsources:\n- https://sleekplan.com/docs/authentication/overview\n- https://sleekplan.com/docs/authentication/single-sign-on\n- https://sleekplan.com/docs/authentication/api-keys\n- https://sleekplan.com/docs/quickstart\ndescription: Authentication mechanisms supported by Sleekplan\nschemes:\n- type: jwt\n  name: JWT SSO\n  evidence: JWT SSO Logging your users into the widget, embed, or standalone page Your server signs tokens with a private key from Settings →\n    Developer Single Sign-On\n  location: body\n  how_to_obtain: Generate a signed JWT on your server using the private SSO key from Settings → Developer and pass it to Sleekplan via the token\n    field in $sleek.setUser()\n- type: http-bearer\n  name: REST API key\n  evidence: Include your API key in the Authorization header of every request as a Bearer token.\n  location:\
  \ header\n  header: Authorization\n  how_to_obtain: Create an API key in Settings → Developer and copy it from the API section\n- type: other\n  name: Webhook secret\n  evidence: You set a ?key= GET parameter when you create the webhook\n  location: query\n  how_to_obtain: Set a secret token when creating the webhook and include it as the 'key' query parameter in incoming requests\n- type: other\n  name: Canvas X-Secret\n  evidence: You set a secret token when installing the Custom Integration\n  location: header\n  header: X-Secret\n  how_to_obtain: Provide a secret token during Custom Integration installation and send it in the X-Secret header\n- type: oauth2\n  name: MCP OAuth\n  evidence: OAuth 2.1 Connecting AI clients (Claude, Cursor, etc.) to your workspace Issued by Sleekplan during the OAuth flow\n  how_to_obtain: Obtain credentials through the Sleekplan OAuth flow (details not provided on the page)\ndocs: https://sleekplan.com/docs/authentication/overview\n"
source_yaml_url: https://artifacts.apis.io/sleekplan-com/authentication/sleekplan-com-authentication.yml
summary_line: 5 schemes
tags:
- Customer Feedback
- Artificial Intelligence
- Software-as-a-Service
- Surveys
- Analytics
---
