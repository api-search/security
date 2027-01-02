---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: brandpresence.dev
    published: true
  dnssec: true
  dnssec_validated: true
  domain: brandpresence.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Feb 21 21:33:04 2027 GMT
  host: brandpresence.dev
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: BrandPresence Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BrandPresence, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: BrandPresence
provider_slug: brandpresence-dev
slug: brandpresence-dev-domain-security
source_filename: brandpresence-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: brandpresence.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 21:33:04 2027 GMT\n  hsts: false\ndomains:\n- domain: brandpresence.dev\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  - openai\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: brandpresence.dev\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/brandpresence-dev/security/brandpresence-dev-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Company
- Artificial Intelligence
- Monitoring
- Search
- Visibility
---
