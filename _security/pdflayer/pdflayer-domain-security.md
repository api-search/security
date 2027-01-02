---
api_specs:
- filename: api-documentation
  format: yaml
  label: pdflayer API
  slug: pdflayer-api
  spec_type: OpenAPI
  url: https://docs.apilayer.com/pdflayer/docs/api-documentation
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
  domain: pdflayer.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - globalsign
  - google
  - microsoft
hosts:
- cert_expires: Jan 29 17:34:39 2027 GMT
  host: pdflayer.com
  hsts: false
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
- cert_expires: Jun 12 18:06:13 2027 GMT
  host: api.pdflayer.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: pdflayer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for pdflayer, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: pdflayer
provider_slug: pdflayer
slug: pdflayer-domain-security
source_filename: pdflayer-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pdflayer.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 17:34:39 2027 GMT\n  hsts: false\n- host: api.pdflayer.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 12 18:06:13 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: pdflayer.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - globalsign\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pdflayer/security/pdflayer-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- PDF
- HTML to PDF
- Document Generation
- Web Capture
- APILayer
- PDF Conversion
---
