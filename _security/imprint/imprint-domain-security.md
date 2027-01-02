---
api_specs:
- filename: imprint-customer-links-api-openapi.yml
  format: yaml
  label: Imprint Customer Links API
  slug: imprint-customer-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imprint/openapi/imprint-customer-links-api-openapi.yml
- filename: imprint-customer-sessions-api-openapi.yml
  format: yaml
  label: Imprint Customer Sessions API
  slug: imprint-customer-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imprint/openapi/imprint-customer-sessions-api-openapi.yml
- filename: imprint-customers-api-openapi.yml
  format: yaml
  label: Imprint Customers API
  slug: imprint-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imprint/openapi/imprint-customers-api-openapi.yml
- filename: imprint-keys-api-openapi.yml
  format: yaml
  label: Imprint Keys API
  slug: imprint-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imprint/openapi/imprint-keys-api-openapi.yml
- filename: imprint-offers-api-openapi.yml
  format: yaml
  label: Imprint Offers API
  slug: imprint-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imprint/openapi/imprint-offers-api-openapi.yml
- filename: imprint-order-events-api-openapi.yml
  format: yaml
  label: Imprint Order Events API
  slug: imprint-order-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imprint/openapi/imprint-order-events-api-openapi.yml
- filename: imprint-orders-api-openapi.yml
  format: yaml
  label: Imprint Orders API
  slug: imprint-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imprint/openapi/imprint-orders-api-openapi.yml
- filename: imprint-payment-methods-api-openapi.yml
  format: yaml
  label: Imprint Payment Methods API
  slug: imprint-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imprint/openapi/imprint-payment-methods-api-openapi.yml
- filename: imprint-rewards-api-openapi.yml
  format: yaml
  label: Imprint Rewards API
  slug: imprint-rewards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imprint/openapi/imprint-rewards-api-openapi.yml
- filename: imprint-simulate-reward-api-openapi.yml
  format: yaml
  label: Imprint Simulate Reward API
  slug: imprint-simulate-reward-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imprint/openapi/imprint-simulate-reward-api-openapi.yml
- filename: imprint-simulate-statement-reward-api-openapi.yml
  format: yaml
  label: Imprint Simulate Statement Reward API
  slug: imprint-simulate-statement-reward-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imprint/openapi/imprint-simulate-statement-reward-api-openapi.yml
- filename: imprint-simulate-transaction-event-api-openapi.yml
  format: yaml
  label: Imprint Simulate Transaction Event API
  slug: imprint-simulate-transaction-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imprint/openapi/imprint-simulate-transaction-event-api-openapi.yml
- filename: imprint-transaction-intents-api-openapi.yml
  format: yaml
  label: Imprint Transaction Intents API
  slug: imprint-transaction-intents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imprint/openapi/imprint-transaction-intents-api-openapi.yml
- filename: imprint-transactions-api-openapi.yml
  format: yaml
  label: Imprint Transactions API
  slug: imprint-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imprint/openapi/imprint-transactions-api-openapi.yml
- filename: imprint-webhooks-api-openapi.yml
  format: yaml
  label: Imprint Webhooks API
  slug: imprint-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imprint/openapi/imprint-webhooks-api-openapi.yml
- filename: imprint-applications-api-openapi.yml
  format: yaml
  label: Imprint Applications API
  slug: imprint-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imprint/openapi/imprint-applications-api-openapi.yml
- filename: imprint-card-designs-api-openapi.yml
  format: yaml
  label: Imprint Card Designs API
  slug: imprint-card-designs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imprint/openapi/imprint-card-designs-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: imprint.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - notion
  - openai
  - stripe
  - twilio
hosts:
- cert_expires: Feb 15 00:41:44 2027 GMT
  host: imprint.co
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
- cert_expires: Feb 27 06:41:00 2027 GMT
  host: docs.imprint.co
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  6 11:50:18 2027 GMT
  host: dev.imprint.co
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
name: Imprint Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Imprint, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Imprint
provider_slug: imprint
slug: imprint-domain-security
source_filename: imprint-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: imprint.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 00:41:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.imprint.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 06:41:00 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: dev.imprint.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 11:50:18 2027 GMT\n  hsts: null\ndomains:\n- domain: imprint.co\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - notion\n  - openai\n  - stripe\n\
  \  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/imprint/security/imprint-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Financial Services
- Fintech
- Credit Cards
- Co-Branded Cards
- Payments
- Loans
- Rewards
- Loyalty
- Embedded Finance
---
