---
api_specs:
- filename: vortexiq-ai-openapi-generated.yml
  format: yaml
  label: Vortex IQ API
  slug: vortexiq-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vortexiq-ai/openapi/_ae-authored/vortexiq-ai-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: www.vortexiq.ai
    published: true
  dnssec: true
  dnssec_validated: false
  domain: vortexiq.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
  - postman
hosts:
- cert_expires: Mar  6 16:27:15 2027 GMT
  host: vortexiq.ai
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Jan 21 18:24:38 2027 GMT
  host: www.vortexiq.ai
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
name: Vortex IQ Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vortex IQ, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Vortex IQ
provider_slug: vortexiq-ai
slug: vortexiq-ai-domain-security
source_filename: vortexiq-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vortexiq.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 16:27:15 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.vortexiq.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 18:24:38 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: vortexiq.ai\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: www.vortexiq.ai\n      alpn:\n      - h2\n\
  \    agents: []\n"
source_yaml_url: https://artifacts.apis.io/vortexiq-ai/security/vortexiq-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- E-Commerce
- Automation
- Software-as-a-Service
- Platform
---
