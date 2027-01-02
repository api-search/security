---
api_specs:
- filename: dualregistry-dev-echo-api-openapi.yml
  format: yaml
  label: Scro Orphan Desk Echo API
  slug: dualregistry-dev-echo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dualregistry-dev/openapi/dualregistry-dev-echo-api-openapi.yml
- filename: dualregistry-dev-index-json-api-openapi.yml
  format: yaml
  label: Scro Orphan Desk Index.json API
  slug: dualregistry-dev-index-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dualregistry-dev/openapi/dualregistry-dev-index-json-api-openapi.yml
- filename: dualregistry-dev-orphandust-api-openapi.yml
  format: yaml
  label: Scro Orphan Desk Orphandust API
  slug: dualregistry-dev-orphandust-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dualregistry-dev/openapi/dualregistry-dev-orphandust-api-openapi.yml
- filename: dualregistry-dev-quote-fee-api-openapi.yml
  format: yaml
  label: Scro Orphan Desk Quote Fee API
  slug: dualregistry-dev-quote-fee-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dualregistry-dev/openapi/dualregistry-dev-quote-fee-api-openapi.yml
- filename: dualregistry-dev-settle-fee-api-openapi.yml
  format: yaml
  label: Scro Orphan Desk Settle Fee API
  slug: dualregistry-dev-settle-fee-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dualregistry-dev/openapi/dualregistry-dev-settle-fee-api-openapi.yml
- filename: dualregistry-dev-stats-json-api-openapi.yml
  format: yaml
  label: Scro Orphan Desk Stats.json API
  slug: dualregistry-dev-stats-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dualregistry-dev/openapi/dualregistry-dev-stats-json-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: dualregistry.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 23 05:29:05 2027 GMT
  host: dualregistry.dev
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Scro Orphan Desk Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Scro Orphan Desk, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Scro Orphan Desk
provider_slug: dualregistry-dev
slug: dualregistry-dev-domain-security
source_filename: dualregistry-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dualregistry.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 05:29:05 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: dualregistry.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dualregistry-dev/security/dualregistry-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- AI Agents
- x402
- A2A
- DeFi
- Cryptocurrency
- Stablecoins
- Payments
- Intent Trading
- Machine Economy
- Agent-Native
---
