---
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: naturalcycles.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - facebook
  - google
  - microsoft
  - notion
  - openai
hosts:
- cert_expires: Mar  3 07:13:15 2027 GMT
  host: www.naturalcycles.com
  hsts: true
  hsts_max_age: 31556926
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
name: Natural Cycles Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Natural Cycles, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Natural Cycles
provider_slug: natural-cycles
slug: natural-cycles-domain-security
source_filename: natural-cycles-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.naturalcycles.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 07:13:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: naturalcycles.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - facebook\n  - google\n  - microsoft\n  - notion\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/natural-cycles/security/natural-cycles-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Health Tech
- Femtech
- Women's Health
- Fertility
- Birth Control
- Cycle Tracking
- Wearables
- Digital Health
- Medical Devices
- Sweden
---
