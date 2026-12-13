---
anonymous_access: false
api_key_in: []
api_specs:
- filename: faxterra-com-account-api-openapi.yml
  format: yaml
  label: FaxTerra Account API
  slug: faxterra-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/faxterra-com/openapi/faxterra-com-account-api-openapi.yml
- filename: faxterra-com-billing-api-openapi.yml
  format: yaml
  label: FaxTerra Billing API
  slug: faxterra-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/faxterra-com/openapi/faxterra-com-billing-api-openapi.yml
- filename: faxterra-com-faxes-api-openapi.yml
  format: yaml
  label: FaxTerra Faxes API
  slug: faxterra-com-faxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/faxterra-com/openapi/faxterra-com-faxes-api-openapi.yml
- filename: faxterra-com-meta-api-openapi.yml
  format: yaml
  label: FaxTerra Meta API
  slug: faxterra-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/faxterra-com/openapi/faxterra-com-meta-api-openapi.yml
- filename: faxterra-com-numbers-api-openapi.yml
  format: yaml
  label: FaxTerra Numbers API
  slug: faxterra-com-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/faxterra-com/openapi/faxterra-com-numbers-api-openapi.yml
- filename: faxterra-com-received-faxes-api-openapi.yml
  format: yaml
  label: FaxTerra Received faxes API
  slug: faxterra-com-received-faxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/faxterra-com/openapi/faxterra-com-received-faxes-api-openapi.yml
- filename: faxterra-com-sign-in-api-openapi.yml
  format: yaml
  label: FaxTerra Sign In API
  slug: faxterra-com-sign-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/faxterra-com/openapi/faxterra-com-sign-in-api-openapi.yml
- filename: faxterra-com-uploads-api-openapi.yml
  format: yaml
  label: FaxTerra Uploads API
  slug: faxterra-com-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/faxterra-com/openapi/faxterra-com-uploads-api-openapi.yml
- filename: faxterra-com-webhooks-api-openapi.yml
  format: yaml
  label: FaxTerra Webhooks API
  slug: faxterra-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/faxterra-com/openapi/faxterra-com-webhooks-api-openapi.yml
auth_types: []
description: Authentication methods for FaxTerra API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: FaxTerra Authentication
name_suffix: Authentication
oauth_flows: []
overview: FaxTerra declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: FaxTerra
provider_slug: faxterra-com
scheme_count: 2
schemes:
- evidence: The samples read the token or API key from FAXTERRA_TOKEN.
  header: Authorization
  how_to_obtain: Obtain a token via POST /auth/token after receiving an email code from POST /auth/email-code.
  location: header
  name: Bearer Token
  type: http-bearer
- evidence: The account's own software can use an API key instead, made by an owner or admin with developer access.
  header: Authorization
  how_to_obtain: Create an API key in the account settings; only owners or admins with developer access can generate it.
  location: header
  name: API Key
  type: apiKey
slug: faxterra-com-authentication
source_filename: faxterra-com-authentication.yml
source_heading: Authentication Profile
source_url: https://faxterra.com/help/signing-a-page
source_yaml: "generated: '2026-12-02'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://faxterra.com/help/signing-a-page\nsources:\n- https://faxterra.com/help/signing-a-page\n- https://faxterra.com/developers/quickstart\ndescription: Authentication methods for FaxTerra API\nschemes:\n- type: http-bearer\n  name: Bearer Token\n  evidence: The samples read the token or API key from FAXTERRA_TOKEN.\n  location: header\n  header: Authorization\n  how_to_obtain: Obtain a token via POST /auth/token after receiving an email code from POST /auth/email-code.\n- type: apiKey\n  name: API Key\n  evidence: The account's own software can use an API key instead, made by an owner or admin with developer access.\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in the account settings; only owners or admins with developer access can generate it.\ndocs: https://faxterra.com/help/signing-a-page\n"
source_yaml_url: https://artifacts.apis.io/faxterra-com/authentication/faxterra-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Fax
- Online Fax
- Communications
---
