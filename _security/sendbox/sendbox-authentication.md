---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Sendbox Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sendbox declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Sendbox
provider_slug: sendbox
scheme_count: 1
schemes:
- environments:
    production: https://developers.sendbox.co/
    staging: https://developers.staging.sendbox.co/
  expiry: none ("access tokens are now permanent and do not expire")
  format: 'Authorization: {your-access-token}'
  header: Authorization
  in: header
  name: accessToken
  obtain: Developer dashboard -> create application (name, description, webhook URL)
  type: apiKey
slug: sendbox-authentication
source_filename: sendbox-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.sendbox.co/authentication/authentication\ndocs: https://docs.sendbox.co/authentication/authentication\nsummary: Create an application in the Sendbox developer dashboard (developers.sendbox.co, or developers.staging.sendbox.co\n  for staging); the app is issued an access token that is sent raw in the Authorization header of every request. Tokens are\n  permanent and do not expire, so there is no refresh flow.\nschemes:\n- name: accessToken\n  type: apiKey\n  in: header\n  header: Authorization\n  format: 'Authorization: {your-access-token}'\n  obtain: Developer dashboard -> create application (name, description, webhook URL)\n  expiry: none (\"access tokens are now permanent and do not expire\")\n  environments:\n    staging: https://developers.staging.sendbox.co/\n    production: https://developers.sendbox.co/\nother:\n- context: WooCommerce store connection (business dashboard)\n  type: oauth2\n  note: For the\
  \ WooCommerce webhooks integration Sendbox issues an OAuth URL that the merchant opens to authorize WooCommerce\n    permissions; this authorizes Sendbox against the store, not API clients against Sendbox.\n  source: https://docs.sendbox.co/webhooks/woocommerce\n- context: OpenCart extension\n  note: The extension registers a webhook URL with Sendbox and receives an app Id and client secret.\n  source: https://docs.sendbox.co/third-party-intergations/opencart-extension\n"
source_yaml_url: https://artifacts.apis.io/sendbox/authentication/sendbox-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Shipping
- Logistics
- E-Commerce
- Payments
- Nigeria
- Africa
- Deliveries
---
