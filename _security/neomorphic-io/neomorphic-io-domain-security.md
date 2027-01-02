---
api_specs:
- filename: neomorphic-io-protocol-doctor-api-openapi.yml
  format: yaml
  label: Neomorphic Protocol doctor API
  slug: neomorphic-io-protocol-doctor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neomorphic-io/openapi/neomorphic-io-protocol-doctor-api-openapi.yml
- filename: neomorphic-io-public-records-api-openapi.yml
  format: yaml
  label: Neomorphic Public records API
  slug: neomorphic-io-public-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neomorphic-io/openapi/neomorphic-io-public-records-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: neomorphic.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 19 22:51:16 2027 GMT
  host: neomorphic.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Neomorphic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Neomorphic, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Neomorphic
provider_slug: neomorphic-io
slug: neomorphic-io-domain-security
source_filename: neomorphic-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: neomorphic.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 22:51:16 2027 GMT\n  hsts: false\ndomains:\n- domain: neomorphic.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/neomorphic-io/security/neomorphic-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Agentic Commerce
- MCP
- A2A
- x402
- Payments
- Protocol Diagnostics
- Developer Tools
- AI Agents
---
