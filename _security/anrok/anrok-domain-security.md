---
api_specs:
- filename: anrok-customer-certificates-api-openapi.yml
  format: yaml
  label: Anrok Customer certificates API
  slug: anrok-customer-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anrok/openapi/anrok-customer-certificates-api-openapi.yml
- filename: anrok-filings-api-openapi.yml
  format: yaml
  label: Anrok Filings API
  slug: anrok-filings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anrok/openapi/anrok-filings-api-openapi.yml
- filename: anrok-product-mappings-api-openapi.yml
  format: yaml
  label: Anrok Product mappings API
  slug: anrok-product-mappings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anrok/openapi/anrok-product-mappings-api-openapi.yml
- filename: anrok-products-api-openapi.yml
  format: yaml
  label: Anrok Products API
  slug: anrok-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anrok/openapi/anrok-products-api-openapi.yml
- filename: anrok-tax-id-validation-api-openapi.yml
  format: yaml
  label: Anrok Tax ID validation API
  slug: anrok-tax-id-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anrok/openapi/anrok-tax-id-validation-api-openapi.yml
- filename: anrok-transactions-api-openapi.yml
  format: yaml
  label: Anrok Transactions API
  slug: anrok-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anrok/openapi/anrok-transactions-api-openapi.yml
- filename: anrok-address-resolution-api-openapi.yml
  format: yaml
  label: Anrok Address resolution API
  slug: anrok-address-resolution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anrok/openapi/anrok-address-resolution-api-openapi.yml
- filename: anrok-customers-api-openapi.yml
  format: yaml
  label: Anrok Customers API
  slug: anrok-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anrok/openapi/anrok-customers-api-openapi.yml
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
  domain: anrok.com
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
  - stripe
hosts:
- cert_expires: Jan 26 21:03:28 2027 GMT
  host: www.anrok.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 25 07:24:17 2027 GMT
  host: apidocs.anrok.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 18:23:13 2027 GMT
  host: api.anrok.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Anrok Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Anrok, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Anrok
provider_slug: anrok
slug: anrok-domain-security
source_filename: anrok-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.anrok.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 21:03:28 2027 GMT\n  hsts: false\n- host: apidocs.anrok.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 07:24:17 2027 GMT\n  hsts: false\n- host: api.anrok.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 18:23:13 2027 GMT\n  hsts: null\ndomains:\n- domain: anrok.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - notion\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/anrok/security/anrok-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Sales Tax
- VAT
- Tax Compliance
- Software-as-a-Service
- Fintech
- Tax Automation
- Nexus
- E-Invoicing
- Tax
---
