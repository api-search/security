---
api_specs:
- filename: appin60-com-address-api-openapi.yml
  format: yaml
  label: ContractLens Address API
  slug: appin60-com-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appin60-com/openapi/appin60-com-address-api-openapi.yml
- filename: appin60-com-audit-api-openapi.yml
  format: yaml
  label: ContractLens Audit API
  slug: appin60-com-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appin60-com/openapi/appin60-com-audit-api-openapi.yml
- filename: appin60-com-gas-api-openapi.yml
  format: yaml
  label: ContractLens Gas API
  slug: appin60-com-gas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appin60-com/openapi/appin60-com-gas-api-openapi.yml
- filename: appin60-com-monitor-api-openapi.yml
  format: yaml
  label: ContractLens Monitor API
  slug: appin60-com-monitor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appin60-com/openapi/appin60-com-monitor-api-openapi.yml
- filename: appin60-com-payability-api-openapi.yml
  format: yaml
  label: ContractLens Payability API
  slug: appin60-com-payability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appin60-com/openapi/appin60-com-payability-api-openapi.yml
- filename: appin60-com-preview-api-openapi.yml
  format: yaml
  label: ContractLens Preview API
  slug: appin60-com-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appin60-com/openapi/appin60-com-preview-api-openapi.yml
- filename: appin60-com-sample-api-openapi.yml
  format: yaml
  label: ContractLens Sample API
  slug: appin60-com-sample-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appin60-com/openapi/appin60-com-sample-api-openapi.yml
- filename: appin60-com-scan-api-openapi.yml
  format: yaml
  label: ContractLens Scan API
  slug: appin60-com-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appin60-com/openapi/appin60-com-scan-api-openapi.yml
- filename: appin60-com-token-api-openapi.yml
  format: yaml
  label: ContractLens Token API
  slug: appin60-com-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appin60-com/openapi/appin60-com-token-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: appin60.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 16 14:00:06 2027 GMT
  host: appin60.com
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
name: ContractLens Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ContractLens, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ContractLens
provider_slug: appin60-com
slug: appin60-com-domain-security
source_filename: appin60-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: appin60.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 14:00:06 2027 GMT\n  hsts: null\ndomains:\n- domain: appin60.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/appin60-com/security/appin60-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Blockchain
- Smart Contracts
- Security
- Cryptocurrency
- x402
- MCP
- AI Agents
- Ethereum
- Risk Analysis
---
