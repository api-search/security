---
api_specs:
- filename: vat-api
  format: yaml
  label: VAT API v2
  slug: vat-api
  spec_type: Postman
  url: https://www.postman.com/vatapi/vat-api-s-public-workspace/documentation/ku592di/vat-api
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vatapi.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - postman
hosts:
- cert_expires: Jun 29 00:12:49 2027 GMT
  host: vatapi.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Mar 20 23:59:59 2027 GMT
  host: eu.vatapi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: VAT API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VAT API, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: VAT API
provider_slug: vatapi
slug: vatapi-domain-security
source_filename: vatapi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vatapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 29 00:12:49 2027 GMT\n  hsts: false\n- host: eu.vatapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 20 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: vatapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - postman\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vatapi/security/vatapi-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- VAT
- Tax
- EU
- United Kingdom
- Compliance
- Invoices
- VIES
- Business Verification
---
