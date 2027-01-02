---
api_specs:
- filename: smartpdf-ru-api-keys-api-openapi.yml
  format: yaml
  label: SmartPDF API Keys API
  slug: smartpdf-ru-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartpdf-ru/openapi/smartpdf-ru-api-keys-api-openapi.yml
- filename: smartpdf-ru-operations-api-openapi.yml
  format: yaml
  label: SmartPDF Operations API
  slug: smartpdf-ru-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartpdf-ru/openapi/smartpdf-ru-operations-api-openapi.yml
- filename: smartpdf-ru-pricing-api-openapi.yml
  format: yaml
  label: SmartPDF Pricing API
  slug: smartpdf-ru-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartpdf-ru/openapi/smartpdf-ru-pricing-api-openapi.yml
- filename: smartpdf-ru-tasks-api-openapi.yml
  format: yaml
  label: SmartPDF Tasks API
  slug: smartpdf-ru-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartpdf-ru/openapi/smartpdf-ru-tasks-api-openapi.yml
- filename: smartpdf-ru-upload-api-openapi.yml
  format: yaml
  label: SmartPDF Upload API
  slug: smartpdf-ru-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartpdf-ru/openapi/smartpdf-ru-upload-api-openapi.yml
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
  dnssec_validated: false
  domain: smartpdf.ru
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan  2 10:23:11 2027 GMT
  host: smartpdf.ru
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan  2 10:23:11 2027 GMT
  host: api.smartpdf.ru
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: SmartPDF Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SmartPDF, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: SmartPDF
provider_slug: smartpdf-ru
slug: smartpdf-ru-domain-security
source_filename: smartpdf-ru-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: smartpdf.ru\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  2 10:23:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.smartpdf.ru\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  2 10:23:11 2027 GMT\n  hsts: null\ndomains:\n- domain: smartpdf.ru\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/smartpdf-ru/security/smartpdf-ru-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- PDF
- Conversion
- Online Tool
- Free
- Russia
---
