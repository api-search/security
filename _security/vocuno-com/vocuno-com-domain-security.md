---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - mcp
      target: vocuno.com
    published: true
  dnssec: true
  dnssec_validated: true
  domain: vocuno.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Jan 30 10:03:10 2027 GMT
  host: vocuno.com
  hsts: true
  hsts_max_age: 86400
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
- cert_expires: Mar 16 07:52:10 2027 GMT
  host: support.vocuno.com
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
name: Vocuno Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vocuno, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Vocuno
provider_slug: vocuno-com
slug: vocuno-com-domain-security
source_filename: vocuno-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vocuno.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 10:03:10 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\n- host: support.vocuno.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 07:52:10 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: vocuno.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: vocuno.com\n      alpn:\n      - mcp\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/vocuno-com/security/vocuno-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- AI Music
- Music Production
- Audio Distribution
- Creative Tools
- Music AI
- Streaming Distribution
---
