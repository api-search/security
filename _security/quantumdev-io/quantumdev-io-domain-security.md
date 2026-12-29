---
api_specs:
- filename: quantumdev-io-events-api-openapi.yml
  format: yaml
  label: QDEV Events API
  slug: quantumdev-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumdev-io/openapi/quantumdev-io-events-api-openapi.yml
- filename: quantumdev-io-members-api-openapi.yml
  format: yaml
  label: QDEV Members API
  slug: quantumdev-io-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumdev-io/openapi/quantumdev-io-members-api-openapi.yml
- filename: quantumdev-io-quantum-computers-api-openapi.yml
  format: yaml
  label: QDEV Quantum computers API
  slug: quantumdev-io-quantum-computers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantumdev-io/openapi/quantumdev-io-quantum-computers-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: quantumdev.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: May 18 13:53:46 2027 GMT
  host: quantumdev.io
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
name: QDEV Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for QDEV, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: QDEV
provider_slug: quantumdev-io
slug: quantumdev-io-domain-security
source_filename: quantumdev-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: quantumdev.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 18 13:53:46 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: quantumdev.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quantumdev-io/security/quantumdev-io-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Quantum Computing
- Developer Education
- Events
- MCP
- Model Context Protocol
- QPU Directory
---
