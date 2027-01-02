---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: snaptrude.com
  mta_sts: true
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Jan 26 17:09:37 2027 GMT
  host: www.snaptrude.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: May 19 11:32:25 2027 GMT
  host: docs.snaptrude.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr 16 23:59:59 2027 GMT
  host: api.snaptrude.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Snaptrude Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Snaptrude, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Snaptrude
provider_slug: snaptrude
slug: snaptrude-domain-security
source_filename: snaptrude-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.snaptrude.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 17:09:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.snaptrude.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 19 11:32:25 2027 GMT\n  hsts: null\n- host: api.snaptrude.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 16 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: snaptrude.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  mx: 6\n  null_mx: false\n  mta_sts:\
  \ true\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/snaptrude/security/snaptrude-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Design
- Architecture
- BIM
- 3D Modeling
- AEC
- Plugins
- Developer Tools
- Software-as-a-Service
---
