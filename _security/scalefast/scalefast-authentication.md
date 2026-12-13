---
anonymous_access: false
api_key_in: []
api_specs:
- filename: scalefast-openapi-generated.yml
  format: yaml
  label: ESW API
  slug: scalefast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scalefast/openapi/_ae-authored/scalefast-openapi-generated.yml
auth_types: []
description: Authentication schemes for ESW APIs
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ESW Authentication
name_suffix: Authentication
oauth_flows: []
overview: ESW declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: ESW
provider_slug: scalefast
scheme_count: 1
schemes:
- evidence: Every ESW API request carries an OAuth 2.0 access token issued by the ESW **Security Token Service (STS)**.
  flows:
  - client_credentials
  header: Authorization
  how_to_obtain: Obtain a sandbox `client_id` and `client_secret` from ESW, then POST a form‑url‑encoded request to the token endpoint with `grant_type=client_credentials`, the desired `scope`, `client_id` and `client_secret`.
  location: header
  name: OAuth2 Client Credentials
  scopes:
  - checkout.preorder.api.all
  - order.transaction.create.api.all
  - order.transaction.get.api.all
  - order.transaction.update.api.all
  - order.transaction.cancel.api.all
  - pricing.advisor.api.all
  - logistics.catalog.api.upload
  - logistics.package.api.all
  - logistics.returns.api.all
  - logistics.inventory.cart.availability.api.read
  token_url: https://security-sts.sandbox.eshopworld.com/connect/token
  type: http-bearer
slug: scalefast-authentication
source_filename: scalefast-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.esw.com/getting-started/get-started-with-esw/quick-start-guide/authentication.md
source_yaml: "generated: '2026-11-30'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.esw.com/getting-started/get-started-with-esw/quick-start-guide/authentication.md\nsources:\n- https://developer.esw.com/getting-started/get-started-with-esw/quick-start-guide/authentication.md\n- https://developer.esw.com/salesforce-commerce-cloud/salesforce-commerce-cloud/additional-integration/jwks-authentication-integration.md\n- https://developer.esw.com/adobe-commerce-magento/additional-features/webhook-jwt-authentication.md\n- https://developer.esw.com/inventory/inventory-api/authentication.md\ndescription: Authentication schemes for ESW APIs\nschemes:\n- type: http-bearer\n  name: OAuth2 Client Credentials\n  evidence: Every ESW API request carries an OAuth 2.0 access token issued by the ESW **Security Token Service (STS)**.\n  location: header\n  header: Authorization\n  flows:\n  - client_credentials\n  token_url: https://security-sts.sandbox.eshopworld.com/connect/token\n\
  \  scopes:\n  - checkout.preorder.api.all\n  - order.transaction.create.api.all\n  - order.transaction.get.api.all\n  - order.transaction.update.api.all\n  - order.transaction.cancel.api.all\n  - pricing.advisor.api.all\n  - logistics.catalog.api.upload\n  - logistics.package.api.all\n  - logistics.returns.api.all\n  - logistics.inventory.cart.availability.api.read\n  how_to_obtain: Obtain a sandbox `client_id` and `client_secret` from ESW, then POST a form‑url‑encoded request to the token endpoint with `grant_type=client_credentials`,\n    the desired `scope`, `client_id` and `client_secret`.\ndocs: https://developer.esw.com/getting-started/get-started-with-esw/quick-start-guide/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/scalefast/authentication/scalefast-authentication.yml
summary_line: 1 scheme
tags:
- E-Commerce
- Platform
- International
- B2B
---
