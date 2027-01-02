---
api_specs:
- filename: lotsofsounds-com-samples-api-openapi.yml
  format: yaml
  label: lotsofsounds-com Samples API
  slug: lotsofsounds-com-samples-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lotsofsounds-com/openapi/lotsofsounds-com-samples-api-openapi.yml
- filename: lotsofsounds-com-sounds-api-openapi.yml
  format: yaml
  label: lotsofsounds-com Sounds API
  slug: lotsofsounds-com-sounds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lotsofsounds-com/openapi/lotsofsounds-com-sounds-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: lotsofsounds.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Mar 16 15:43:17 2027 GMT
  host: lotsofsounds.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 15:31:48 2027 GMT
  host: www.lotsofsounds.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  8 23:59:59 2027 GMT
  host: api.lotsofsounds.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: lotsofsounds-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for lotsofsounds-com, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: lotsofsounds-com
provider_slug: lotsofsounds-com
slug: lotsofsounds-com-domain-security
source_filename: lotsofsounds-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lotsofsounds.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 15:43:17 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.lotsofsounds.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 15:31:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.lotsofsounds.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: lotsofsounds.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lotsofsounds-com/security/lotsofsounds-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Audio
- Free
- CC0
---
