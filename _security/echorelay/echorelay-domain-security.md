---
api_specs:
- filename: echorelay-keys-api-openapi.yml
  format: yaml
  label: EchoRelay Keys API
  slug: echorelay-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echorelay/openapi/echorelay-keys-api-openapi.yml
- filename: echorelay-projects-api-openapi.yml
  format: yaml
  label: EchoRelay Projects API
  slug: echorelay-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echorelay/openapi/echorelay-projects-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      - http/1.1
      target: echorelay.dev
    published: true
  dnssec: true
  dnssec_validated: true
  domain: echorelay.dev
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  8 11:08:31 2027 GMT
  host: echorelay.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  8 11:08:31 2027 GMT
  host: docs.echorelay.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  8 11:08:31 2027 GMT
  host: api.echorelay.dev
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: EchoRelay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EchoRelay, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: EchoRelay
provider_slug: echorelay
slug: echorelay-domain-security
source_filename: echorelay-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: echorelay.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 11:08:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.echorelay.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 11:08:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.echorelay.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 11:08:31 2027 GMT\n  hsts: null\ndomains:\n- domain: echorelay.dev\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    -\
  \ target: echorelay.dev\n      alpn:\n      - h2\n      - http/1.1\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/echorelay/security/echorelay-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Integration
- Platform
- Automation
- No-Code
- Company
---
