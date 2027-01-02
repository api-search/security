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
      - h2
      target: www.findem.ai
    published: true
  dnssec: false
  dnssec_validated: false
  domain: findem.ai
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - google
  - microsoft
  - openai
  - stripe
hosts:
- cert_expires: Jan 19 21:21:57 2027 GMT
  host: www.findem.ai
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: May 25 11:33:35 2027 GMT
  host: app.findem.ai
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Findem Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Findem, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Findem
provider_slug: findem
slug: findem-domain-security
source_filename: findem-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.findem.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 21:21:57 2027 GMT\n  hsts: false\n- host: app.findem.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 25 11:33:35 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: findem.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - openai\n  - stripe\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: www.findem.ai\n      alpn:\n   \
  \   - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/findem/security/findem-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Talent Intelligence
- AI Sourcing
- Talent Analytics
- AI Agents
- Embedded AI
- Human Resources
---
