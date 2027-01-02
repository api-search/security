---
api_specs:
- filename: brawsr-io-checkpoints-api-openapi.yml
  format: yaml
  label: brawsr Checkpoints API
  slug: brawsr-io-checkpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brawsr-io/openapi/brawsr-io-checkpoints-api-openapi.yml
- filename: brawsr-io-operations-api-openapi.yml
  format: yaml
  label: brawsr Operations API
  slug: brawsr-io-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brawsr-io/openapi/brawsr-io-operations-api-openapi.yml
- filename: brawsr-io-sessions-api-openapi.yml
  format: yaml
  label: brawsr Sessions API
  slug: brawsr-io-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brawsr-io/openapi/brawsr-io-sessions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: brawsr.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  5 13:11:12 2027 GMT
  host: brawsr.io
  hsts: null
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
name: brawsr Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for brawsr, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: brawsr
provider_slug: brawsr-io
slug: brawsr-io-domain-security
source_filename: brawsr-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: brawsr.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 13:11:12 2027 GMT\n  hsts: null\ndomains:\n- domain: brawsr.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/brawsr-io/security/brawsr-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Browser Automation
- Browser-as-a-Service
- Chrome DevTools Protocol
- AI Agents
- MCP
- Checkpoints
---
