---
api_specs:
- filename: corveil-io-clients-openapi-generated.yml
  format: yaml
  label: Corveil AI Gateway
  slug: corveil-ai-gateway
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corveil-io/openapi/_ae-authored/corveil-io-clients-openapi-generated.yml
- filename: corveil-io-core-openapi-generated.yml
  format: yaml
  label: Corveil Webhooks
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corveil-io/openapi/_ae-authored/corveil-io-core-openapi-generated.yml
- filename: corveil-io-sensors-openapi-generated.yml
  format: yaml
  label: Corveil Sensors API
  slug: sensors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corveil-io/openapi/_ae-authored/corveil-io-sensors-openapi-generated.yml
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
  domain: corveil.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 18 23:59:59 2027 GMT
  host: corveil.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Corveil Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Corveil, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Corveil
provider_slug: corveil-io
slug: corveil-io-domain-security
source_filename: corveil-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: corveil.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: corveil.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/corveil-io/security/corveil-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- AI Gateway
- Knowledge Graph
- MCP
- AI Governance
- LLM
- Agents
- Developer Tools
---
