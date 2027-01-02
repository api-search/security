---
api_specs:
- filename: nexart-io-core-openapi-generated.yml
  format: yaml
  label: NexArt Attestation Node API
  slug: nexart-attestation-node-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nexart-io/openapi/_ae-authored/nexart-io-core-openapi-generated.yml
- filename: nexart-io-evidence-bridge-openapi-generated.yml
  format: yaml
  label: NexArt Evidence Bridge API
  slug: nexart-evidence-bridge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nexart-io/openapi/_ae-authored/nexart-io-evidence-bridge-openapi-generated.yml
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
  domain: nexart.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 21:08:49 2027 GMT
  host: nexart.io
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
name: NexArt Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NexArt, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: NexArt
provider_slug: nexart-io
slug: nexart-io-domain-security
source_filename: nexart-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nexart.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 21:08:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: nexart.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nexart-io/security/nexart-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- AI Governance
- Verification
- Attestation
- Audit Trail
- Cryptography
- MCP
- Compliance
- Agents
---
