---
description: ''
domains:
- bimi: false
  caa:
  - clever-cajeta-98f47d.netlify.app.
  dmarc: false
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: xcelsa.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  4 15:03:46 2027 GMT
  host: xcelsa.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Xcelsa Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Xcelsa Labs, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Xcelsa Labs
provider_slug: xcelsa-labs
slug: xcelsa-labs-domain-security
source_filename: xcelsa-labs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: xcelsa.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 15:03:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: xcelsa.ai\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - clever-cajeta-98f47d.netlify.app.\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xcelsa-labs/security/xcelsa-labs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Company
- Artificial Intelligence
- Semiconductors
- Chip Design
- EDA
- Formal Verification
- Hardware Optimization
---
