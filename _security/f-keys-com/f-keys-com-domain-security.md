---
api_specs:
- filename: f-keys-com-measurement-tables-api-openapi.yml
  format: yaml
  label: F-Keys Creative LLC Measurement tables API
  slug: f-keys-com-measurement-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/f-keys-com/openapi/f-keys-com-measurement-tables-api-openapi.yml
- filename: f-keys-com-status-api-openapi.yml
  format: yaml
  label: F-Keys Creative LLC Status API
  slug: f-keys-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/f-keys-com/openapi/f-keys-com-status-api-openapi.yml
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
  domain: f-keys.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  8 20:21:54 2027 GMT
  host: f-keys.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: F-Keys Creative LLC Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for F-Keys Creative LLC, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: F-Keys Creative LLC
provider_slug: f-keys-com
slug: f-keys-com-domain-security
source_filename: f-keys-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: f-keys.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 20:21:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: f-keys.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/f-keys-com/security/f-keys-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Software Studio
- Web Development
- Verification Tools
- Florida
- Small Business
---
