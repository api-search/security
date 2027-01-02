---
api_specs:
- filename: domob-reporting-api-openapi.yml
  format: yaml
  label: domob Reporting API
  slug: domob-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/domob/openapi/domob-reporting-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: domob.cn
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 28 18:52:17 2027 GMT
  host: www.domob.cn
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- host: developer.domob.cn
  https: false
  https_record:
    present: false
- host: adx.domob.cn
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: domob Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for domob, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: domob
provider_slug: domob
slug: domob-domain-security
source_filename: domob-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.domob.cn\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 28 18:52:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.domob.cn\n  https_record:\n    present: false\n  https: false\n- host: adx.domob.cn\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: domob.cn\n  dnssec: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/domob/security/domob-domain-security.yml
summary_line: TLSv1.2 · HSTS
tags:
- Company
- Advertising
- Mobile
- AdTech
- Marketing
- SDK
- DSP
- Monetization
- Reporting
- China
---
