---
anonymous_access: false
api_key_in: []
api_specs:
- filename: webmecanik-openapi-generated.yml
  format: yaml
  label: Webmecanik Automation API
  slug: webmecanik-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webmecanik/openapi/_ae-authored/webmecanik-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Webmecanik Authentication
name_suffix: Authentication
oauth_flows: []
overview: Webmecanik declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Webmecanik
provider_slug: webmecanik
scheme_count: 1
schemes:
- credentials: Created in Settings -> API Credentials (/s/credentials/new) of the customer instance.
  flows:
    authorizationCode:
      authorizationUrl: https://{your-domain}/oauth/v2/authorize
      tokenUrl: https://{your-domain}/oauth/v2/token
    clientCredentials:
      note: Client Credentials grant type is only available for credentials created by admin users.
      tokenUrl: https://{your-domain}/oauth/v2/token
  refresh_tokens: true
  token_lifetime_seconds: 3600
  token_type: Bearer
  type: oauth2
slug: webmecanik-authentication
source_filename: webmecanik-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: searched\nsource: https://developers.webmecanik.com/automation/authentication\ndocs: https://developers.webmecanik.com/automation/authentication\nschemes:\n- type: oauth2\n  flows:\n    clientCredentials:\n      tokenUrl: https://{your-domain}/oauth/v2/token\n      note: Client Credentials grant type is only available for credentials created by admin users.\n    authorizationCode:\n      authorizationUrl: https://{your-domain}/oauth/v2/authorize\n      tokenUrl: https://{your-domain}/oauth/v2/token\n  token_type: Bearer\n  token_lifetime_seconds: 3600\n  refresh_tokens: true\n  credentials: Created in Settings -> API Credentials (/s/credentials/new) of the customer instance.\n"
source_yaml_url: https://artifacts.apis.io/webmecanik/authentication/webmecanik-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Marketing Automation
- CRM
- Email Marketing
- Lead Management
- Webhook
- OAuth
---
