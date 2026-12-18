---
anonymous_access: false
api_key_in: []
api_specs:
- filename: docketqa-com-openapi-generated.yml
  format: yaml
  label: Docket API
  slug: docketqa-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docketqa-com/openapi/_ae-authored/docketqa-com-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Docket Authentication
name_suffix: Authentication
oauth_flows: []
overview: Docket declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Docket
provider_slug: docketqa-com
scheme_count: 1
schemes:
- description: All API requests require an `X-API-KEY` header. You can find your API key in your Docket account CI/CD tab (https://app.docketqa.com/).
  guidance: Keep your API key secret. Do not expose it in client-side code or public repositories.
  in: header
  name: apiKey
  parameter: X-API-KEY
  provisioning: Self-serve from the CI/CD tab of the Docket app.
  spec_scheme: apiKey
  type: apiKey
slug: docketqa-com-authentication
source_filename: docketqa-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://docs.docketqa.com/api-reference/introduction.md\ndocs: https://docs.docketqa.com/api-reference/introduction\nname: Docket authentication\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: X-API-KEY\n  description: All API requests require an `X-API-KEY` header. You can find your API key in your Docket account CI/CD tab (https://app.docketqa.com/).\n  provisioning: Self-serve from the CI/CD tab of the Docket app.\n  guidance: Keep your API key secret. Do not expose it in client-side code or public repositories.\n  spec_scheme: apiKey\noauth2: false\nwebhook_signing:\n  algorithm: HMAC-SHA256\n  header: X-Docket-Signature\n  format: v1,t=<timestamp>,s=<hex signature>\n  secret: shared webhook secret configured in company settings\n  source: https://docs.docketqa.com/essentials/webhooks.md\n"
source_yaml_url: https://artifacts.apis.io/docketqa-com/authentication/docketqa-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- QA Testing
- Test Automation
- End-to-End Testing
- Artificial Intelligence
- Mobile Testing
- Continuous Integration
- Developer Tools
---
