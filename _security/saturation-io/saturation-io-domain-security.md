---
api_specs:
- filename: saturation-io-budget-api-openapi.yml
  format: yaml
  label: Saturation Budget API
  slug: saturation-io-budget-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturation-io/openapi/saturation-io-budget-api-openapi.yml
- filename: saturation-io-comments-api-openapi.yml
  format: yaml
  label: Saturation Comments API
  slug: saturation-io-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturation-io/openapi/saturation-io-comments-api-openapi.yml
- filename: saturation-io-connections-api-openapi.yml
  format: yaml
  label: Saturation Connections API
  slug: saturation-io-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturation-io/openapi/saturation-io-connections-api-openapi.yml
- filename: saturation-io-contacts-api-openapi.yml
  format: yaml
  label: Saturation Contacts API
  slug: saturation-io-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturation-io/openapi/saturation-io-contacts-api-openapi.yml
- filename: saturation-io-documents-api-openapi.yml
  format: yaml
  label: Saturation Documents API
  slug: saturation-io-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturation-io/openapi/saturation-io-documents-api-openapi.yml
- filename: saturation-io-library-api-openapi.yml
  format: yaml
  label: Saturation Library API
  slug: saturation-io-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturation-io/openapi/saturation-io-library-api-openapi.yml
- filename: saturation-io-meta-api-openapi.yml
  format: yaml
  label: Saturation Meta API
  slug: saturation-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturation-io/openapi/saturation-io-meta-api-openapi.yml
- filename: saturation-io-payment-requests-api-openapi.yml
  format: yaml
  label: Saturation Payment Requests API
  slug: saturation-io-payment-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturation-io/openapi/saturation-io-payment-requests-api-openapi.yml
- filename: saturation-io-payments-api-openapi.yml
  format: yaml
  label: Saturation Payments API
  slug: saturation-io-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturation-io/openapi/saturation-io-payments-api-openapi.yml
- filename: saturation-io-projects-api-openapi.yml
  format: yaml
  label: Saturation Projects API
  slug: saturation-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturation-io/openapi/saturation-io-projects-api-openapi.yml
- filename: saturation-io-purchase-orders-api-openapi.yml
  format: yaml
  label: Saturation Purchase Orders API
  slug: saturation-io-purchase-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturation-io/openapi/saturation-io-purchase-orders-api-openapi.yml
- filename: saturation-io-search-api-openapi.yml
  format: yaml
  label: Saturation Search API
  slug: saturation-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturation-io/openapi/saturation-io-search-api-openapi.yml
- filename: saturation-io-spaces-api-openapi.yml
  format: yaml
  label: Saturation Spaces API
  slug: saturation-io-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturation-io/openapi/saturation-io-spaces-api-openapi.yml
- filename: saturation-io-transactions-api-openapi.yml
  format: yaml
  label: Saturation Transactions API
  slug: saturation-io-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturation-io/openapi/saturation-io-transactions-api-openapi.yml
- filename: saturation-io-webhook-subscriptions-api-openapi.yml
  format: yaml
  label: Saturation Webhook Subscriptions API
  slug: saturation-io-webhook-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saturation-io/openapi/saturation-io-webhook-subscriptions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      - h3
      target: saturation.io
    published: true
  dnssec: true
  dnssec_validated: true
  domain: saturation.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - facebook
  - google
  - microsoft
  - openai
  - stripe
hosts:
- cert_expires: Mar 10 12:44:03 2027 GMT
  host: saturation.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 02:10:32 2027 GMT
  host: docs.saturation.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 20 06:53:14 2027 GMT
  host: next-api.saturation.io
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Saturation Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Saturation, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Saturation
provider_slug: saturation-io
slug: saturation-io-domain-security
source_filename: saturation-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: saturation.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 12:44:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.saturation.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 02:10:32 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: next-api.saturation.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 06:53:14 2027 GMT\n  hsts: null\ndomains:\n- domain: saturation.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - facebook\n  - google\n  - microsoft\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: saturation.io\n      alpn:\n      - h2\n      - h3\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/saturation-io/security/saturation-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Film
- Production
- Finance
- Software-as-a-Service
- Media
---
