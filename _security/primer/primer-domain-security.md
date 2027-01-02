---
api_specs:
- filename: primer-client-session-api-api-openapi.yml
  format: yaml
  label: Primer Client Session API
  slug: primer-client-session-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/primer/openapi/primer-client-session-api-api-openapi.yml
- filename: primer-dispute-chargebacks-webhooks-api-openapi.yml
  format: yaml
  label: Primer Dispute & Chargebacks Webhooks API
  slug: primer-dispute-chargebacks-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/primer/openapi/primer-dispute-chargebacks-webhooks-api-openapi.yml
- filename: primer-payment-methods-api-api-openapi.yml
  format: yaml
  label: Primer Payment Methods API
  slug: primer-payment-methods-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/primer/openapi/primer-payment-methods-api-api-openapi.yml
- filename: primer-payment-webhooks-api-openapi.yml
  format: yaml
  label: Primer Payment Webhooks API
  slug: primer-payment-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/primer/openapi/primer-payment-webhooks-api-openapi.yml
- filename: primer-payments-api-api-openapi.yml
  format: yaml
  label: Primer Payments API
  slug: primer-payments-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/primer/openapi/primer-payments-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: primer.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - notion
  - openai
  - stripe
hosts:
- cert_expires: Jun 22 07:12:39 2027 GMT
  host: primer.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 23:59:59 2027 GMT
  host: api.primer.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 23:59:59 2027 GMT
  host: api.sandbox.primer.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Primer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Primer, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Primer
provider_slug: primer
slug: primer-domain-security
source_filename: primer-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: primer.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 22 07:12:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.primer.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 23:59:59 2027 GMT\n  hsts: null\n- host: api.sandbox.primer.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: primer.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - notion\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/primer/security/primer-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Payment Orchestration
- Payment Processing
- Fintech
- Fraud Prevention
- Smart Routing
- Checkout
- Payment Methods
- Reconciliation
- Webhook
---
