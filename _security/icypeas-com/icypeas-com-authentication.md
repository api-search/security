---
anonymous_access: false
api_key_in: []
api_specs:
- filename: icypeas-com-openapi-generated.yml
  format: yaml
  label: Icypeas API
  slug: icypeas-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/icypeas-com/openapi/_ae-authored/icypeas-com-openapi-generated.yml
auth_types: []
description: 'Icypeas API authentication supports two methods: a simple API key sent in the Authorization header, and an optional signed request using HMAC‑SHA1.'
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Icypeas Authentication
name_suffix: Authentication
oauth_flows: []
overview: Icypeas declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Icypeas
provider_slug: icypeas-com
scheme_count: 2
schemes:
- evidence: Your API key identifies your Icypeas account. Every request you send must include it.
  header: Authorization
  how_to_obtain: Create an Icypeas account, open the API page in the app, activate API access and copy the value shown in the **API Key** field.
  location: header
  name: API key
  type: apiKey
- evidence: If your key could be intercepted, or your security policy requires it, sign each request with your **API secret**.
  header: Authorization
  how_to_obtain: Obtain the API secret from the API page in the Icypeas app (Reveal the secret key) and compute the HMAC‑SHA1 signature as described.
  location: header
  name: Signed request
  type: hmac
slug: icypeas-com-authentication
source_filename: icypeas-com-authentication.yml
source_heading: Authentication Profile
source_url: https://api-doc.icypeas.com/api-key.md
source_yaml: "generated: '2026-12-09'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://api-doc.icypeas.com/api-key.md\nsources:\n- https://api-doc.icypeas.com/api-key.md\n- https://api-doc.icypeas.com/authentication.md\n- https://api-doc.icypeas.com/getting-started.md\n- https://api-doc.icypeas.com/quickstart/verify-email.md\ndescription: 'Icypeas API authentication supports two methods: a simple API key sent in the Authorization header, and an optional signed request\n  using HMAC‑SHA1.'\nschemes:\n- type: apiKey\n  name: API key\n  evidence: Your API key identifies your Icypeas account. Every request you send must include it.\n  location: header\n  header: Authorization\n  how_to_obtain: Create an Icypeas account, open the API page in the app, activate API access and copy the value shown in the **API Key** field.\n- type: hmac\n  name: Signed request\n  evidence: If your key could be intercepted, or your security policy requires it, sign each request with\
  \ your **API secret**.\n  location: header\n  header: Authorization\n  how_to_obtain: Obtain the API secret from the API page in the Icypeas app (Reveal the secret key) and compute the HMAC‑SHA1 signature as described.\nnote: 'Both methods also require the `Content-Type: application/json` header; the signed request additionally requires the `X-ROCK-TIMESTAMP`\n  header.'\ndocs: https://api-doc.icypeas.com/api-key.md\n"
source_yaml_url: https://artifacts.apis.io/icypeas-com/authentication/icypeas-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- B2B
- Email
- Data Enrichment
---
