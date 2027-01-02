---
api_specs:
- filename: mcaptcha-openapi.yml
  format: yaml
  label: mCaptcha Guard API
  slug: mcaptcha-guard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcaptcha/openapi/mcaptcha-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: mcaptcha.org
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 15 12:55:12 2027 GMT
  host: mcaptcha.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.mcaptcha.org
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: mCaptcha Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for mCaptcha, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: mCaptcha
provider_slug: mcaptcha
slug: mcaptcha-domain-security
source_filename: mcaptcha-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mcaptcha.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 12:55:12 2027 GMT\n  hsts: false\n- host: api.mcaptcha.org\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: mcaptcha.org\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mcaptcha/security/mcaptcha-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Company
- CAPTCHA
- Privacy
- Open Source
- PoW
- Security
---
