---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - a2a
      - mcp
      target: www.engineeringleaders.io
    published: true
  dnssec: true
  dnssec_validated: true
  domain: engineeringleaders.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 13:43:49 2027 GMT
  host: engineeringleaders.io
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Feb  3 15:55:28 2027 GMT
  host: www.engineeringleaders.io
  hsts: true
  hsts_max_age: 15552000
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: engineeringleaders-io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for engineeringleaders-io, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: engineeringleaders-io
provider_slug: engineeringleaders-io
slug: engineeringleaders-io-domain-security
source_filename: engineeringleaders-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: engineeringleaders.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 13:43:49 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: www.engineeringleaders.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 15:55:28 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: engineeringleaders.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n\
  \    index:\n    - target: www.engineeringleaders.io\n      alpn:\n      - a2a\n      - mcp\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/engineeringleaders-io/security/engineeringleaders-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Community
- Leadership
- Event
- Membership
---
