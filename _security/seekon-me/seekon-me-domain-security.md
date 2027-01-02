---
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
  domain: seekon.me
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Jan 19 03:36:49 2027 GMT
  host: seekon.me
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 18:30:37 2027 GMT
  host: www.seekon.me
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.seekon.me
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SeekOnMe Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SeekOnMe, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: SeekOnMe
provider_slug: seekon-me
slug: seekon-me-domain-security
source_filename: seekon-me-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: seekon.me\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 03:36:49 2027 GMT\n  hsts: false\n- host: www.seekon.me\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 18:30:37 2027 GMT\n  hsts: false\n- host: api.seekon.me\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: seekon.me\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/seekon-me/security/seekon-me-domain-security.yml
summary_line: TLSv1.3
tags:
- Artificial Intelligence
- Commerce
- Product Data
- Catalog
- AI Agents
---
