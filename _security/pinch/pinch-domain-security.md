---
api_specs:
- filename: pinch-calculate-fees-api-openapi.yml
  format: yaml
  label: Pinch Calculate Fees API
  slug: pinch-calculate-fees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch/openapi/pinch-calculate-fees-api-openapi.yml
- filename: pinch-connect-api-openapi.yml
  format: yaml
  label: Pinch Connect API
  slug: pinch-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch/openapi/pinch-connect-api-openapi.yml
- filename: pinch-fees-api-openapi.yml
  format: yaml
  label: Pinch Fees API
  slug: pinch-fees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch/openapi/pinch-fees-api-openapi.yml
- filename: pinch-merchants-api-openapi.yml
  format: yaml
  label: Pinch Merchants API
  slug: pinch-merchants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch/openapi/pinch-merchants-api-openapi.yml
- filename: pinch-payers-api-openapi.yml
  format: yaml
  label: Pinch Payers API
  slug: pinch-payers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch/openapi/pinch-payers-api-openapi.yml
- filename: pinch-payment-links-api-openapi.yml
  format: yaml
  label: Pinch Payment Links API
  slug: pinch-payment-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch/openapi/pinch-payment-links-api-openapi.yml
- filename: pinch-payments-api-openapi.yml
  format: yaml
  label: Pinch Payments API
  slug: pinch-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch/openapi/pinch-payments-api-openapi.yml
- filename: pinch-plans-api-openapi.yml
  format: yaml
  label: Pinch Plans API
  slug: pinch-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch/openapi/pinch-plans-api-openapi.yml
- filename: pinch-refund-api-openapi.yml
  format: yaml
  label: Pinch Refund API
  slug: pinch-refund-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch/openapi/pinch-refund-api-openapi.yml
- filename: pinch-refunds-api-openapi.yml
  format: yaml
  label: Pinch Refunds API
  slug: pinch-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch/openapi/pinch-refunds-api-openapi.yml
- filename: pinch-sources-api-openapi.yml
  format: yaml
  label: Pinch Sources API
  slug: pinch-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch/openapi/pinch-sources-api-openapi.yml
- filename: pinch-subscriptions-api-openapi.yml
  format: yaml
  label: Pinch Subscriptions API
  slug: pinch-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch/openapi/pinch-subscriptions-api-openapi.yml
- filename: pinch-test-api-openapi.yml
  format: yaml
  label: Pinch Test API
  slug: pinch-test-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch/openapi/pinch-test-api-openapi.yml
- filename: pinch-transfers-api-openapi.yml
  format: yaml
  label: Pinch Transfers API
  slug: pinch-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch/openapi/pinch-transfers-api-openapi.yml
- filename: pinch-webhooks-api-openapi.yml
  format: yaml
  label: Pinch Webhooks API
  slug: pinch-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch/openapi/pinch-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bookpinch.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
  - openai
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: getpinch.com.au
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - facebook
  - google
  - hubspot
  - microsoft
hosts:
- cert_expires: Feb 19 23:46:49 2027 GMT
  host: bookpinch.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 12:07:25 2027 GMT
  host: docs.getpinch.com.au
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
- cert_expires: Apr  6 23:59:59 2027 GMT
  host: api.getpinch.com.au
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Pinch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pinch, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Pinch
provider_slug: pinch
slug: pinch-domain-security
source_filename: pinch-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bookpinch.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 23:46:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.getpinch.com.au\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 12:07:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.getpinch.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  6 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: bookpinch.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n- domain: getpinch.com.au\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - facebook\n  - google\n  - hubspot\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pinch/security/pinch-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Payments
- Medical Spa
- Health Tech
---
