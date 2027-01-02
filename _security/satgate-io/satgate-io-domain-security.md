---
api_specs:
- filename: satgate-io-guides-openapi-generated.yml
  format: yaml
  label: SatGate – Economic Firewall for AI Agents guides API
  slug: guides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/satgate-io/openapi/_ae-authored/satgate-io-guides-openapi-generated.yml
- filename: satgate-io-reference-openapi-generated.yml
  format: yaml
  label: SatGate – Economic Firewall for AI Agents reference API
  slug: reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/satgate-io/openapi/_ae-authored/satgate-io-reference-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-28'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: satgate.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  3 05:49:22 2027 GMT
  host: satgate.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SatGate – Economic Firewall for AI Agents Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SatGate – Economic Firewall for AI Agents, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: SatGate – Economic Firewall for AI Agents
provider_slug: satgate-io
slug: satgate-io-domain-security
source_filename: satgate-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: satgate.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 05:49:22 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: satgate.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/satgate-io/security/satgate-io-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- AI
- Security
- Budgeting
- MCP
- Governance
---
