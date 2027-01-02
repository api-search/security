---
api_specs:
- filename: overview
  format: yaml
  label: Razorpay Core REST API
  slug: core-api
  spec_type: Postman
  url: https://www.postman.com/razorpaydev/razorpay-public-workspace/overview
- filename: razorpay-webhooks-asyncapi.yml
  format: yaml
  label: Razorpay Webhooks
  slug: webhooks
  spec_type: AsyncAPI
  url: https://raw.githubusercontent.com/api-evangelist/razorpay/refs/heads/main/asyncapi/razorpay-webhooks-asyncapi.yml
- filename: razorpay-orders-api-openapi.yml
  format: yaml
  label: Razorpay Orders API
  slug: razorpay-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/razorpay/openapi/razorpay-orders-api-openapi.yml
- filename: razorpay-payments-api-openapi.yml
  format: yaml
  label: Razorpay Payments API
  slug: razorpay-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/razorpay/openapi/razorpay-payments-api-openapi.yml
- filename: razorpay-refunds-api-openapi.yml
  format: yaml
  label: Razorpay Refunds API
  slug: razorpay-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/razorpay/openapi/razorpay-refunds-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: razorpay.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - miro
  - openai
  - postman
hosts:
- cert_expires: Mar 22 23:59:59 2027 GMT
  host: razorpay.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 27 23:59:59 2027 GMT
  host: api.razorpay.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Razorpay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Razorpay, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Razorpay
provider_slug: razorpay
slug: razorpay-domain-security
source_filename: razorpay-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: razorpay.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 22 23:59:59 2027 GMT\n  hsts: null\n- host: api.razorpay.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 27 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: razorpay.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - openai\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/razorpay/security/razorpay-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Payments
- Payment Gateway
- Fintech
- India
- UPI
- Subscription
- Payouts
- Checkout
- A2A
- Payment Processing
---
