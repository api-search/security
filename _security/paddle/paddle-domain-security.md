---
api_specs:
- filename: paddle-addresses-api-openapi.yml
  format: yaml
  label: Paddle Addresses API
  slug: paddle-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paddle/openapi/paddle-addresses-api-openapi.yml
- filename: paddle-adjustments-api-openapi.yml
  format: yaml
  label: Paddle Adjustments API
  slug: paddle-adjustments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paddle/openapi/paddle-adjustments-api-openapi.yml
- filename: paddle-businesses-api-openapi.yml
  format: yaml
  label: Paddle Businesses API
  slug: paddle-businesses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paddle/openapi/paddle-businesses-api-openapi.yml
- filename: paddle-customers-api-openapi.yml
  format: yaml
  label: Paddle Customers API
  slug: paddle-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paddle/openapi/paddle-customers-api-openapi.yml
- filename: paddle-discounts-api-openapi.yml
  format: yaml
  label: Paddle Discounts API
  slug: paddle-discounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paddle/openapi/paddle-discounts-api-openapi.yml
- filename: paddle-event-types-api-openapi.yml
  format: yaml
  label: Paddle Event Types API
  slug: paddle-event-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paddle/openapi/paddle-event-types-api-openapi.yml
- filename: paddle-events-api-openapi.yml
  format: yaml
  label: Paddle Events API
  slug: paddle-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paddle/openapi/paddle-events-api-openapi.yml
- filename: paddle-notification-settings-api-openapi.yml
  format: yaml
  label: Paddle Notification Settings API
  slug: paddle-notification-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paddle/openapi/paddle-notification-settings-api-openapi.yml
- filename: paddle-notifications-api-openapi.yml
  format: yaml
  label: Paddle Notifications API
  slug: paddle-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paddle/openapi/paddle-notifications-api-openapi.yml
- filename: paddle-prices-api-openapi.yml
  format: yaml
  label: Paddle Prices API
  slug: paddle-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paddle/openapi/paddle-prices-api-openapi.yml
- filename: paddle-products-api-openapi.yml
  format: yaml
  label: Paddle Products API
  slug: paddle-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paddle/openapi/paddle-products-api-openapi.yml
- filename: paddle-reports-api-openapi.yml
  format: yaml
  label: Paddle Reports API
  slug: paddle-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paddle/openapi/paddle-reports-api-openapi.yml
- filename: paddle-subscriptions-api-openapi.yml
  format: yaml
  label: Paddle Subscriptions API
  slug: paddle-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paddle/openapi/paddle-subscriptions-api-openapi.yml
- filename: paddle-transactions-api-openapi.yml
  format: yaml
  label: Paddle Transactions API
  slug: paddle-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paddle/openapi/paddle-transactions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: paddle.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - miro
  - notion
  - openai
  - postman
  - stripe
hosts:
- cert_expires: Mar 10 16:53:54 2027 GMT
  host: www.paddle.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 25 02:43:42 2027 GMT
  host: developer.paddle.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 16 18:02:25 2027 GMT
  host: api.paddle.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Paddle Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Paddle, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Paddle
provider_slug: paddle
slug: paddle-domain-security
source_filename: paddle-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.paddle.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 16:53:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.paddle.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 02:43:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.paddle.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 18:02:25 2027 GMT\n  hsts: null\ndomains:\n- domain: paddle.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n\
  \  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - notion\n  - openai\n  - postman\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/paddle/security/paddle-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Billing
- Payments
- Subscription
- Merchant of Record
- Software-as-a-Service
---
