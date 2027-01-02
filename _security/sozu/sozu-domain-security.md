---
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
  domain: sozu.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  5 16:13:47 2027 GMT
  host: www.sozu.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: docs.sozu.io
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Sozu Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sozu, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Sozu
provider_slug: sozu
slug: sozu-domain-security
source_filename: sozu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sozu.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 16:13:47 2027 GMT\n  hsts: false\n- host: docs.sozu.io\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: sozu.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sozu/security/sozu-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Proxy
- Reverse Proxy
- Load Balancing
- Rust
- Open Source
---
