---
api_specs:
- filename: spade-card-enrichment-api-openapi.yml
  format: yaml
  label: Spade Card Enrichment API
  slug: spade-card-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spade/openapi/spade-card-enrichment-api-openapi.yml
- filename: spade-category-action-triggers-api-openapi.yml
  format: yaml
  label: Spade Category Action Triggers API
  slug: spade-category-action-triggers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spade/openapi/spade-category-action-triggers-api-openapi.yml
- filename: spade-category-personalization-api-openapi.yml
  format: yaml
  label: Spade Category Personalization API
  slug: spade-category-personalization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spade/openapi/spade-category-personalization-api-openapi.yml
- filename: spade-feedback-and-reporting-api-openapi.yml
  format: yaml
  label: Spade Feedback and Reporting API
  slug: spade-feedback-and-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spade/openapi/spade-feedback-and-reporting-api-openapi.yml
- filename: spade-merchant-action-triggers-api-openapi.yml
  format: yaml
  label: Spade Merchant Action Triggers API
  slug: spade-merchant-action-triggers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spade/openapi/spade-merchant-action-triggers-api-openapi.yml
- filename: spade-merchant-search-api-openapi.yml
  format: yaml
  label: Spade Merchant Search API
  slug: spade-merchant-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spade/openapi/spade-merchant-search-api-openapi.yml
- filename: spade-transfer-enrichment-api-openapi.yml
  format: yaml
  label: Spade Transfer Enrichment API
  slug: spade-transfer-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spade/openapi/spade-transfer-enrichment-api-openapi.yml
- filename: spade-universal-enrichment-api-openapi.yml
  format: yaml
  label: Spade Universal Enrichment API
  slug: spade-universal-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spade/openapi/spade-universal-enrichment-api-openapi.yml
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
  domain: spade.com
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
  - google
  - microsoft
  - openai
  - slack
hosts:
- cert_expires: Feb 28 23:21:18 2027 GMT
  host: www.spade.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 02:23:21 2027 GMT
  host: docs.spade.com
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
- cert_expires: Jun  5 02:59:06 2027 GMT
  host: east.api.spade.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Spade Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Spade, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Spade
provider_slug: spade
slug: spade-domain-security
source_filename: spade-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.spade.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 23:21:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.spade.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 02:23:21 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: east.api.spade.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  5 02:59:06 2027 GMT\n  hsts: null\ndomains:\n- domain: spade.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n \
  \ tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spade/security/spade-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Financial Services
- Transaction Enrichment
- Merchant Intelligence
- Payments
- Data Enrichment
- Fraud and Risk
- Fintech
- A2A
---
