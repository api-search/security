---
api_specs:
- filename: axol-io-capabilities-api-openapi.yml
  format: yaml
  label: Axol Capabilities API
  slug: axol-io-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axol-io/openapi/axol-io-capabilities-api-openapi.yml
- filename: axol-io-intents-api-openapi.yml
  format: yaml
  label: Axol Intents API
  slug: axol-io-intents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axol-io/openapi/axol-io-intents-api-openapi.yml
- filename: axol-io-keys-api-openapi.yml
  format: yaml
  label: Axol Keys API
  slug: axol-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axol-io/openapi/axol-io-keys-api-openapi.yml
- filename: axol-io-prices-api-openapi.yml
  format: yaml
  label: Axol Prices API
  slug: axol-io-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axol-io/openapi/axol-io-prices-api-openapi.yml
- filename: axol-io-referrals-api-openapi.yml
  format: yaml
  label: Axol Referrals API
  slug: axol-io-referrals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axol-io/openapi/axol-io-referrals-api-openapi.yml
- filename: axol-io-settlements-api-openapi.yml
  format: yaml
  label: Axol Settlements API
  slug: axol-io-settlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axol-io/openapi/axol-io-settlements-api-openapi.yml
- filename: axol-io-shielded-api-openapi.yml
  format: yaml
  label: Axol Shielded API
  slug: axol-io-shielded-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axol-io/openapi/axol-io-shielded-api-openapi.yml
- filename: axol-io-solver-api-openapi.yml
  format: yaml
  label: Axol Solver API
  slug: axol-io-solver-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axol-io/openapi/axol-io-solver-api-openapi.yml
- filename: axol-io-stealth-api-openapi.yml
  format: yaml
  label: Axol Stealth API
  slug: axol-io-stealth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axol-io/openapi/axol-io-stealth-api-openapi.yml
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
  domain: axol.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  8 17:05:06 2027 GMT
  host: axol.io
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
name: Axol Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Axol, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Axol
provider_slug: axol-io
slug: axol-io-domain-security
source_filename: axol-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: axol.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 17:05:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: axol.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/axol-io/security/axol-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Agentic Commerce
- Payments
- Blockchain
- MCP
- Elixir
- Open Source
- Zero Knowledge
---
