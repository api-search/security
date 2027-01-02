---
api_specs:
- filename: overflow-campaigns-api-openapi.yml
  format: yaml
  label: Overflow Campaigns API
  slug: overflow-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overflow/openapi/overflow-campaigns-api-openapi.yml
- filename: overflow-chargebacks-api-openapi.yml
  format: yaml
  label: Overflow Chargebacks API
  slug: overflow-chargebacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overflow/openapi/overflow-chargebacks-api-openapi.yml
- filename: overflow-contributions-api-openapi.yml
  format: yaml
  label: Overflow Contributions API
  slug: overflow-contributions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overflow/openapi/overflow-contributions-api-openapi.yml
- filename: overflow-deposits-api-openapi.yml
  format: yaml
  label: Overflow Deposits API
  slug: overflow-deposits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overflow/openapi/overflow-deposits-api-openapi.yml
- filename: overflow-donors-api-openapi.yml
  format: yaml
  label: Overflow Donors API
  slug: overflow-donors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overflow/openapi/overflow-donors-api-openapi.yml
- filename: overflow-locations-api-openapi.yml
  format: yaml
  label: Overflow Locations API
  slug: overflow-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overflow/openapi/overflow-locations-api-openapi.yml
- filename: overflow-payment-methods-api-openapi.yml
  format: yaml
  label: Overflow Payment Methods API
  slug: overflow-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overflow/openapi/overflow-payment-methods-api-openapi.yml
- filename: overflow-payments-api-openapi.yml
  format: yaml
  label: Overflow Payments API
  slug: overflow-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overflow/openapi/overflow-payments-api-openapi.yml
- filename: overflow-refunds-api-openapi.yml
  format: yaml
  label: Overflow Refunds API
  slug: overflow-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overflow/openapi/overflow-refunds-api-openapi.yml
- filename: overflow-status-api-openapi.yml
  format: yaml
  label: Overflow Status API
  slug: overflow-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overflow/openapi/overflow-status-api-openapi.yml
- filename: overflow-subscriptions-api-openapi.yml
  format: yaml
  label: Overflow Subscriptions API
  slug: overflow-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overflow/openapi/overflow-subscriptions-api-openapi.yml
- filename: overflow-tap-api-openapi.yml
  format: yaml
  label: Overflow Tap API
  slug: overflow-tap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overflow/openapi/overflow-tap-api-openapi.yml
- filename: overflow-webhooks-api-openapi.yml
  format: yaml
  label: Overflow Webhooks API
  slug: overflow-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overflow/openapi/overflow-webhooks-api-openapi.yml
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
  domain: overflow.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Jan 27 21:16:25 2027 GMT
  host: www.overflow.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  5 19:48:49 2027 GMT
  host: docs.overflow.co
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr 14 23:59:59 2027 GMT
  host: server.overflow.co
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Overflow Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Overflow, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Overflow
provider_slug: overflow
slug: overflow-domain-security
source_filename: overflow-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.overflow.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 21:16:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.overflow.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 19:48:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: server.overflow.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 14 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: overflow.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/overflow/security/overflow-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fintech
- Payments
- Donations
- Fundraising
- Non-Profit
- Giving
- Recurring Payments
- Webhook
- Cryptocurrency
---
