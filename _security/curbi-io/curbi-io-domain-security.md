---
api_specs:
- filename: curbi-io-check-api-openapi.yml
  format: yaml
  label: Curbi Check API
  slug: curbi-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curbi-io/openapi/curbi-io-check-api-openapi.yml
- filename: curbi-io-budget-api-openapi.yml
  format: yaml
  label: Curbi Budget API
  slug: curbi-io-budget-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curbi-io/openapi/curbi-io-budget-api-openapi.yml
- filename: curbi-io-check-records-api-openapi.yml
  format: yaml
  label: Curbi Check Records API
  slug: curbi-io-check-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curbi-io/openapi/curbi-io-check-records-api-openapi.yml
- filename: curbi-io-usage-api-openapi.yml
  format: yaml
  label: Curbi Usage API
  slug: curbi-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curbi-io/openapi/curbi-io-usage-api-openapi.yml
- filename: curbi-io-well-known-api-openapi.yml
  format: yaml
  label: Curbi .well Known API
  slug: curbi-io-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curbi-io/openapi/curbi-io-well-known-api-openapi.yml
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
  domain: curbi.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 21:26:33 2027 GMT
  host: curbi.io
  hsts: true
  hsts_max_age: 7776000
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
name: Curbi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Curbi, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Curbi
provider_slug: curbi-io
slug: curbi-io-domain-security
source_filename: curbi-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: curbi.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 21:26:33 2027 GMT\n  hsts: true\n  hsts_max_age: 7776000\ndomains:\n- domain: curbi.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/curbi-io/security/curbi-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- AI Agents
- Policy Checks
- Guardrails
- Verification
- MCP
- Developer Tools
- Receipts
---
