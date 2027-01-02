---
api_specs:
- filename: losalidirect-com-brands-api-openapi.yml
  format: yaml
  label: Losali Brands API
  slug: losalidirect-com-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/losalidirect-com/openapi/losalidirect-com-brands-api-openapi.yml
- filename: losalidirect-com-meta-api-openapi.yml
  format: yaml
  label: Losali Meta API
  slug: losalidirect-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/losalidirect-com/openapi/losalidirect-com-meta-api-openapi.yml
- filename: losalidirect-com-numbers-api-openapi.yml
  format: yaml
  label: Losali Numbers API
  slug: losalidirect-com-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/losalidirect-com/openapi/losalidirect-com-numbers-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: losalidirect.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 15:58:58 2027 GMT
  host: losalidirect.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 03:50:39 2027 GMT
  host: api.losalidirect.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Losali Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Losali, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Losali
provider_slug: losalidirect-com
slug: losalidirect-com-domain-security
source_filename: losalidirect-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: losalidirect.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 15:58:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.losalidirect.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 03:50:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: losalidirect.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/losalidirect-com/security/losalidirect-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Telephony
- Expatriates
- French Services
- Web App
- Spanish Entrepreneur
---
