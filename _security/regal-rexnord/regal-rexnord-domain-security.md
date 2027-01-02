---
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
  domain: regalrexnord.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - cisco
  - docusign
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Jan 22 05:26:04 2027 GMT
  host: www.regalrexnord.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: developer.regalrexnord.com
  https: false
  https_record:
    present: false
- host: api.regalrexnord.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Regal Rexnord Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Regal Rexnord, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Regal Rexnord
provider_slug: regal-rexnord
slug: regal-rexnord-domain-security
source_filename: regal-rexnord-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.regalrexnord.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 05:26:04 2027 GMT\n  hsts: null\n- host: developer.regalrexnord.com\n  https_record:\n    present: false\n  https: false\n- host: api.regalrexnord.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: regalrexnord.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - google\n  - microsoft\n  - miro\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/regal-rexnord/security/regal-rexnord-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Industrial
- Motion Control
- Manufacturing
- Electric Motors
- Power Transmission
- Industrial Manufacturing
- HVAC
- Power Generation
---
