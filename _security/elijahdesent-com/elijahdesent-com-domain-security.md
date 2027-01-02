---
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
  domain: elijahdesent.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 25 14:53:35 2027 GMT
  host: elijahdesent.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 14:19:38 2027 GMT
  host: www.elijahdesent.com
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
name: elijahdesent-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for elijahdesent-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: elijahdesent-com
provider_slug: elijahdesent-com
slug: elijahdesent-com-domain-security
source_filename: elijahdesent-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: elijahdesent.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 14:53:35 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.elijahdesent.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 14:19:38 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: elijahdesent.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/elijahdesent-com/security/elijahdesent-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Website Design
- AI Editing
- Hosting
- Small Business
- Churches
- Real Estate
- Non-Profit
- Gyms
---
