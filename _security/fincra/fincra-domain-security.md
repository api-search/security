---
api_specs:
- filename: fincra-account-resolution-api-openapi.yml
  format: yaml
  label: Fincra Account Resolution API
  slug: fincra-account-resolution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincra/openapi/fincra-account-resolution-api-openapi.yml
- filename: fincra-banks-api-openapi.yml
  format: yaml
  label: Fincra Banks API
  slug: fincra-banks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincra/openapi/fincra-banks-api-openapi.yml
- filename: fincra-beneficiaries-api-openapi.yml
  format: yaml
  label: Fincra Beneficiaries API
  slug: fincra-beneficiaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincra/openapi/fincra-beneficiaries-api-openapi.yml
- filename: fincra-collections-api-openapi.yml
  format: yaml
  label: Fincra Collections API
  slug: fincra-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincra/openapi/fincra-collections-api-openapi.yml
- filename: fincra-conversions-api-openapi.yml
  format: yaml
  label: Fincra Conversions API
  slug: fincra-conversions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincra/openapi/fincra-conversions-api-openapi.yml
- filename: fincra-payouts-api-openapi.yml
  format: yaml
  label: Fincra Payouts API
  slug: fincra-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincra/openapi/fincra-payouts-api-openapi.yml
- filename: fincra-quotes-api-openapi.yml
  format: yaml
  label: Fincra Quotes API
  slug: fincra-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincra/openapi/fincra-quotes-api-openapi.yml
- filename: fincra-virtual-accounts-api-openapi.yml
  format: yaml
  label: Fincra Virtual Accounts API
  slug: fincra-virtual-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincra/openapi/fincra-virtual-accounts-api-openapi.yml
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
  domain: fincra.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Feb 13 18:49:43 2027 GMT
  host: www.fincra.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 28 16:38:34 2027 GMT
  host: docs.fincra.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 13 18:49:43 2027 GMT
  host: api.fincra.com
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
name: Fincra Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fincra, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Fincra
provider_slug: fincra
slug: fincra-domain-security
source_filename: fincra-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fincra.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 18:49:43 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: docs.fincra.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 16:38:34 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: api.fincra.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 18:49:43 2027 GMT\n  hsts: null\ndomains:\n- domain: fincra.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  -\
  \ atlassian\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fincra/security/fincra-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Cross-Border
- Collection
- Payouts
- Foreign Exchange
- Fintech
- Africa
- Cross-Border Payments
---
