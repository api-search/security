---
anonymous_access: false
api_key_in: []
api_specs:
- filename: zest-co-openapi-generated.yml
  format: yaml
  label: Zest Partners API
  slug: zest-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zest-co/openapi/_ae-authored/zest-co-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Zest Authentication
name_suffix: Authentication
oauth_flows: []
overview: Zest declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Zest
provider_slug: zest-co
scheme_count: 1
schemes:
- description: All API requests must include your API key in the x-api-key header.
  failure: If you receive a 401 UNAUTHORIZED response, your API key may be invalid or expired. Contact Zest support.
  id: apiKey
  in: header
  name: x-api-key
  provisioning: API access is provisioned by Zest. Contact support to request an API key for your organization.
  rotation: We will also notify you when we recommend rotating your key.
  self_service: false
  type: apiKey
  verify_operation: get_api_partners_health_check
slug: zest-co-authentication
source_filename: zest-co-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://help.zest.co/en/articles/14041095-how-to-access-storefront-report-data-via-api\ndocs: https://help.zest.co/en/articles/14041095-how-to-access-storefront-report-data-via-api\nname: Zest authentication\nschemes:\n- id: apiKey\n  type: apiKey\n  in: header\n  name: x-api-key\n  description: All API requests must include your API key in the x-api-key header.\n  provisioning: API access is provisioned by Zest. Contact support to request an API key for your organization.\n  self_service: false\n  verify_operation: get_api_partners_health_check\n  failure: If you receive a 401 UNAUTHORIZED response, your API key may be invalid or expired. Contact Zest support.\n  rotation: We will also notify you when we recommend rotating your key.\n"
source_yaml_url: https://artifacts.apis.io/zest-co/authentication/zest-co-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Gifting
- Corporate Gifting
- E-Commerce
- Shopify
- Checkout
- Reporting
---
