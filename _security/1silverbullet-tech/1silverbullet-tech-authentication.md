---
anonymous_access: false
api_key_in: []
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: 1SilverBullet Authentication
name_suffix: Authentication
oauth_flows: []
overview: 1SilverBullet secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: 1SilverBullet
provider_slug: 1silverbullet-tech
scheme_count: 1
schemes:
- applies_to:
  - Insurance Gateway API
  - Wealth FD Management Gateway API
  - PMS/AIF Management Gateway API
  credential_issuance: relationship-manager
  description: For accessing the API, a valid API key & secret must be passed. You can obtain one by connecting with your relationship manager at 1Silverbullet.
  header: 'Authorization: Basic <base64(API_KEY:API_SECRET)>'
  name: basicAuth
  scheme: basic
  self_serve: false
  sources:
  - https://docs.1silverbullet.tech/docs/insurance/retail/apiDocs/insurance-gateway-api
  - https://docs.1silverbullet.tech/docs/wealth/pms/apiDocs/wealth-management-gateway-api
  - https://docs.1silverbullet.tech/docs/wealth/fd/apiGuide/2023-10-27-wealth-fd-management-gateway-api
  type: http
slug: 1silverbullet-tech-authentication
source_filename: 1silverbullet-tech-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: 1SilverBullet authentication\ngenerated: '2026-12-30'\nmethod: searched\nsource: https://docs.1silverbullet.tech/docs/insurance/retail/apiDocs/insurance-gateway-api\ndocs: https://docs.1silverbullet.tech/docs/wealth/fd/apiGuide/2023-10-27-wealth-fd-management-gateway-api\nsummary: Every 1SilverBullet gateway API (Insurance, Wealth FD, PMS/AIF) uses HTTP Basic authentication with an API key as username and an API secret as password; credentials are issued by a 1SilverBullet relationship manager, and the infosec FAQ states gateways also authenticate on IP whitelisting and distributorId.\nschemes:\n- name: basicAuth\n  type: http\n  scheme: basic\n  description: \"For accessing the API, a valid API key & secret must be passed. You can obtain one by connecting with your relationship manager at 1Silverbullet.\"\n  header: 'Authorization: Basic <base64(API_KEY:API_SECRET)>'\n  credential_issuance: relationship-manager\n  self_serve: false\n  applies_to:\n  - Insurance Gateway\
  \ API\n  - Wealth FD Management Gateway API\n  - PMS/AIF Management Gateway API\n  sources:\n  - https://docs.1silverbullet.tech/docs/insurance/retail/apiDocs/insurance-gateway-api\n  - https://docs.1silverbullet.tech/docs/wealth/pms/apiDocs/wealth-management-gateway-api\n  - https://docs.1silverbullet.tech/docs/wealth/fd/apiGuide/2023-10-27-wealth-fd-management-gateway-api\nadditional_controls:\n- control: IP whitelisting and distributorId\n  quote: \"Our gateways authenticate requests based on credentials and IP whitelisting and distributorId.\"\n  source: https://docs.1silverbullet.tech/docs/faq/infosec/\n"
source_yaml_url: https://artifacts.apis.io/1silverbullet-tech/authentication/1silverbullet-tech-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Insurance
- Embedded Insurance
- Wealth Management
- Fixed Deposits
- Fintech
- India
- Distribution
---
