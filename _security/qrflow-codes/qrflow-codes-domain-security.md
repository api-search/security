---
api_specs:
- filename: qrflow-codes-account-api-openapi.yml
  format: yaml
  label: QRFLOW.codes Account API
  slug: qrflow-codes-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrflow-codes/openapi/qrflow-codes-account-api-openapi.yml
- filename: qrflow-codes-analytics-api-openapi.yml
  format: yaml
  label: QRFLOW.codes Analytics API
  slug: qrflow-codes-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrflow-codes/openapi/qrflow-codes-analytics-api-openapi.yml
- filename: qrflow-codes-catalog-api-openapi.yml
  format: yaml
  label: QRFLOW.codes Catalog API
  slug: qrflow-codes-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrflow-codes/openapi/qrflow-codes-catalog-api-openapi.yml
- filename: qrflow-codes-codes-api-openapi.yml
  format: yaml
  label: QRFLOW.codes Codes API
  slug: qrflow-codes-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrflow-codes/openapi/qrflow-codes-codes-api-openapi.yml
- filename: qrflow-codes-domains-api-openapi.yml
  format: yaml
  label: QRFLOW.codes Domains API
  slug: qrflow-codes-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrflow-codes/openapi/qrflow-codes-domains-api-openapi.yml
- filename: qrflow-codes-products-api-openapi.yml
  format: yaml
  label: QRFLOW.codes Products API
  slug: qrflow-codes-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrflow-codes/openapi/qrflow-codes-products-api-openapi.yml
- filename: qrflow-codes-webhooks-api-openapi.yml
  format: yaml
  label: QRFLOW.codes Webhooks API
  slug: qrflow-codes-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrflow-codes/openapi/qrflow-codes-webhooks-api-openapi.yml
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
  domain: qrflow.codes
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 07:14:59 2027 GMT
  host: qrflow.codes
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: QRFLOW.codes Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for QRFLOW.codes, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: QRFLOW.codes
provider_slug: qrflow-codes
slug: qrflow-codes-domain-security
source_filename: qrflow-codes-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: qrflow.codes\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 07:14:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: qrflow.codes\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/qrflow-codes/security/qrflow-codes-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- QR Codes
- Dynamic QR
- Software-as-a-Service
---
