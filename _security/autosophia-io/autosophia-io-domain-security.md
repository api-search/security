---
api_specs:
- filename: autosophia-io-onchain-api-openapi.yml
  format: yaml
  label: Autosophia Onchain API
  slug: autosophia-io-onchain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autosophia-io/openapi/autosophia-io-onchain-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: autosophia.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 10 23:23:59 2027 GMT
  host: autosophia.io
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
name: Autosophia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Autosophia, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Autosophia
provider_slug: autosophia-io
slug: autosophia-io-domain-security
source_filename: autosophia-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: autosophia.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 23:23:59 2027 GMT\n  hsts: null\ndomains:\n- domain: autosophia.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/autosophia-io/security/autosophia-io-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- MCP
- x402
- Blockchain
- Solana
- Base
- Cryptocurrency
- AI Agents
- Token Risk
- Video Generation
- Payments
---
