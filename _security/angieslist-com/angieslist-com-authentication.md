---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Angie’s List Authentication
name_suffix: Authentication
oauth_flows: []
overview: Angie’s List declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Angie’s List
provider_slug: angieslist-com
scheme_count: 1
schemes:
- description: Angi supports API key-based authentication for securing lead posts to your endpoint. If authentication is required, Angi will include a partner-provided API key in the request header. The API key has a maximum length of 160 characters. Partners must provide their API key to their Angi contact for configuration.
  header: x-api-key
  in: header
  max_length: 160
  name: partnerApiKey
  provisioning: Partner supplies the key to its Angi contact (crmintegrations@angi.com).
  quote: Currently, the only supported authentication mechanism is via an x-api-key header.
  type: apiKey
slug: angieslist-com-authentication
source_filename: angieslist-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: searched\nsource: https://intercom.help/angi/en/articles/15304819-angi-lead-integration-api\ndocs: https://intercom.help/angi/en/articles/15304819-angi-lead-integration-api\ndirection: outbound-push\nnote: Angi publishes no callable API. The Lead Integration API is an outbound push in which Angi POSTs leads to a partner\n  endpoint; the authentication described is what Angi presents TO the partner's endpoint, not a credential for calling Angi.\nschemes:\n- name: partnerApiKey\n  type: apiKey\n  in: header\n  header: x-api-key\n  description: 'Angi supports API key-based authentication for securing lead posts to your endpoint. If authentication is\n    required, Angi will include a partner-provided API key in the request header. The API key has a maximum length of 160\n    characters. Partners must provide their API key to their Angi contact for configuration.'\n  max_length: 160\n  provisioning: Partner supplies the key to its Angi contact (crmintegrations@angi.com).\n\
  \  quote: 'Currently, the only supported authentication mechanism is via an x-api-key header.'\n"
source_yaml_url: https://artifacts.apis.io/angieslist-com/authentication/angieslist-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Home Services
- Marketplace
- Contractors
- Reviews
- Consumer
---
