---
api_specs:
- filename: openmm-io-account-api-openapi.yml
  format: yaml
  label: OpenMM Account API
  slug: openmm-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmm-io/openapi/openmm-io-account-api-openapi.yml
- filename: openmm-io-cardano-api-openapi.yml
  format: yaml
  label: OpenMM Cardano API
  slug: openmm-io-cardano-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmm-io/openapi/openmm-io-cardano-api-openapi.yml
- filename: openmm-io-health-api-openapi.yml
  format: yaml
  label: OpenMM Health API
  slug: openmm-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmm-io/openapi/openmm-io-health-api-openapi.yml
- filename: openmm-io-market-data-api-openapi.yml
  format: yaml
  label: OpenMM Market Data API
  slug: openmm-io-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmm-io/openapi/openmm-io-market-data-api-openapi.yml
- filename: openmm-io-orders-api-openapi.yml
  format: yaml
  label: OpenMM Orders API
  slug: openmm-io-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmm-io/openapi/openmm-io-orders-api-openapi.yml
- filename: openmm-io-price-api-openapi.yml
  format: yaml
  label: OpenMM Price API
  slug: openmm-io-price-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmm-io/openapi/openmm-io-price-api-openapi.yml
- filename: openmm-io-strategy-api-openapi.yml
  format: yaml
  label: OpenMM Strategy API
  slug: openmm-io-strategy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmm-io/openapi/openmm-io-strategy-api-openapi.yml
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
  domain: openmm.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 31 19:06:43 2027 GMT
  host: agents.openmm.io
  hsts: false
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
- cert_expires: Feb  3 18:19:38 2027 GMT
  host: docs.openmm.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 31 15:21:35 2027 GMT
  host: mcp.openmm.io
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: OpenMM Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenMM, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: OpenMM
provider_slug: openmm-io
slug: openmm-io-domain-security
source_filename: openmm-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agents.openmm.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 19:06:43 2027 GMT\n  hsts: false\n- host: docs.openmm.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 18:19:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mcp.openmm.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 15:21:35 2027 GMT\n  hsts: null\ndomains:\n- domain: openmm.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/openmm-io/security/openmm-io-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Cryptocurrency
- Market Making
- Trading
- MCP
- Agent Skills
- Open Source
- Cardano
- x402
---
