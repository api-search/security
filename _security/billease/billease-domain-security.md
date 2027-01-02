---
api_specs:
- filename: billease-be-store-admin-api-api-openapi.yml
  format: yaml
  label: Billease Be Store Admin API
  slug: billease-be-store-admin-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billease/openapi/billease-be-store-admin-api-api-openapi.yml
- filename: billease-be-transactions-api-api-openapi.yml
  format: yaml
  label: Billease Be Transactions API
  slug: billease-be-transactions-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billease/openapi/billease-be-transactions-api-api-openapi.yml
- filename: billease-categories-api-openapi.yml
  format: yaml
  label: Billease Categories API
  slug: billease-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billease/openapi/billease-categories-api-openapi.yml
- filename: billease-products-api-openapi.yml
  format: yaml
  label: Billease Products API
  slug: billease-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billease/openapi/billease-products-api-openapi.yml
- filename: billease-trx-api-openapi.yml
  format: yaml
  label: Billease Trx API
  slug: billease-trx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/billease/openapi/billease-trx-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: billease.ph
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb  1 13:07:32 2027 GMT
  host: billease.ph
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: dev.billease.ph
  https: false
  https_record:
    present: false
- cert_expires: Feb 13 03:00:40 2027 GMT
  host: trx-test.billease.ph
  hsts: null
  https: true
  https_record:
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Billease Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Billease, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Billease
provider_slug: billease
slug: billease-domain-security
source_filename: billease-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: billease.ph\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 13:07:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: dev.billease.ph\n  https_record:\n    present: false\n  https: false\n- host: trx-test.billease.ph\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 03:00:40 2027 GMT\n  hsts: null\ndomains:\n- domain: billease.ph\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/billease/security/billease-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Fintech
- Buy Now Pay Later
- Philippines
- Loans
---
