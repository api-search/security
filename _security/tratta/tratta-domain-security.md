---
api_specs:
- filename: tratta-bulk-operations-api-openapi.yml
  format: yaml
  label: Tratta Bulk Operations API
  slug: tratta-bulk-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tratta/openapi/tratta-bulk-operations-api-openapi.yml
- filename: tratta-charges-api-openapi.yml
  format: yaml
  label: Tratta Charges API
  slug: tratta-charges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tratta/openapi/tratta-charges-api-openapi.yml
- filename: tratta-customer-sessions-api-openapi.yml
  format: yaml
  label: Tratta Customer Sessions API
  slug: tratta-customer-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tratta/openapi/tratta-customer-sessions-api-openapi.yml
- filename: tratta-customers-api-openapi.yml
  format: yaml
  label: Tratta Customers API
  slug: tratta-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tratta/openapi/tratta-customers-api-openapi.yml
- filename: tratta-debt-accounts-api-openapi.yml
  format: yaml
  label: Tratta Debt Accounts API
  slug: tratta-debt-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tratta/openapi/tratta-debt-accounts-api-openapi.yml
- filename: tratta-payment-methods-api-openapi.yml
  format: yaml
  label: Tratta Payment Methods API
  slug: tratta-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tratta/openapi/tratta-payment-methods-api-openapi.yml
- filename: tratta-payment-plans-api-openapi.yml
  format: yaml
  label: Tratta Payment Plans API
  slug: tratta-payment-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tratta/openapi/tratta-payment-plans-api-openapi.yml
- filename: tratta-tickets-api-openapi.yml
  format: yaml
  label: Tratta Tickets API
  slug: tratta-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tratta/openapi/tratta-tickets-api-openapi.yml
- filename: tratta-transactions-api-openapi.yml
  format: yaml
  label: Tratta Transactions API
  slug: tratta-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tratta/openapi/tratta-transactions-api-openapi.yml
- filename: tratta-webhooks-api-openapi.yml
  format: yaml
  label: Tratta Webhooks API
  slug: tratta-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tratta/openapi/tratta-webhooks-api-openapi.yml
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
  domain: tratta.io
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
  - openai
  - postman
  - twilio
hosts:
- cert_expires: Mar  3 21:23:57 2027 GMT
  host: www.tratta.io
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
- cert_expires: Jan 21 05:06:51 2027 GMT
  host: docs.tratta.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 16 23:59:59 2027 GMT
  host: api.tratta.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Tratta Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tratta, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Tratta
provider_slug: tratta
slug: tratta-domain-security
source_filename: tratta-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tratta.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 21:23:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.tratta.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 05:06:51 2027 GMT\n  hsts: false\n- host: api.tratta.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: tratta.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - openai\n  - postman\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tratta/security/tratta-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Billing
- Collection
- Payments
- Debt Collection
- Fintech
---
