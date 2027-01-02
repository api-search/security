---
api_specs:
- filename: notch-financial-bank-accounts-api-openapi.yml
  format: yaml
  label: Notch Bank Accounts API
  slug: notch-financial-bank-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notch-financial/openapi/notch-financial-bank-accounts-api-openapi.yml
- filename: notch-financial-customers-api-openapi.yml
  format: yaml
  label: Notch Customers API
  slug: notch-financial-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notch-financial/openapi/notch-financial-customers-api-openapi.yml
- filename: notch-financial-invoices-api-openapi.yml
  format: yaml
  label: Notch Invoices API
  slug: notch-financial-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notch-financial/openapi/notch-financial-invoices-api-openapi.yml
- filename: notch-financial-payment-methods-api-openapi.yml
  format: yaml
  label: Notch Payment Methods API
  slug: notch-financial-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notch-financial/openapi/notch-financial-payment-methods-api-openapi.yml
- filename: notch-financial-payments-api-openapi.yml
  format: yaml
  label: Notch Payments API
  slug: notch-financial-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notch-financial/openapi/notch-financial-payments-api-openapi.yml
- filename: notch-financial-webhooks-api-openapi.yml
  format: yaml
  label: Notch Webhooks API
  slug: notch-financial-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/notch-financial/openapi/notch-financial-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: notch.financial
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 12 02:41:02 2027 GMT
  host: www.notch.financial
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
- host: api.notch.financial
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Notch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Notch, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Notch
provider_slug: notch-financial
slug: notch-financial-domain-security
source_filename: notch-financial-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.notch.financial\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 02:41:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.notch.financial\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: notch.financial\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/notch-financial/security/notch-financial-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Accounts Receivable
- Accounts Payable
- B2B Payments
- Invoicing
- Fintech
---
