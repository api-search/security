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
  domain: innerspace.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
  - miro
  - notion
  - openai
hosts:
- cert_expires: Feb  6 07:53:48 2027 GMT
  host: innerspace.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 23:37:27 2027 GMT
  host: developers.innerspace.io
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
- cert_expires: Feb 13 03:54:59 2027 GMT
  host: api.innerspace.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: InnerSpace Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for InnerSpace, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: InnerSpace
provider_slug: innerspace
slug: innerspace-domain-security
source_filename: innerspace-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: innerspace.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 07:53:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.innerspace.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 23:37:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.innerspace.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 03:54:59 2027 GMT\n  hsts: null\ndomains:\n- domain: innerspace.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  - notion\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/innerspace/security/innerspace-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Workplace Analytics
- Occupancy
- Space Utilization
- Real Estate
- Wi-Fi Location
- Building Insights
- GraphQL
- Hybrid Workplace
- PropTech
---
