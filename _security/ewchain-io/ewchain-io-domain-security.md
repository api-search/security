---
api_specs:
- filename: ewchain-io-account-api-openapi.yml
  format: yaml
  label: ewchain.io Account API
  slug: ewchain-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ewchain-io/openapi/ewchain-io-account-api-openapi.yml
- filename: ewchain-io-auth-api-openapi.yml
  format: yaml
  label: ewchain.io Auth API
  slug: ewchain-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ewchain-io/openapi/ewchain-io-auth-api-openapi.yml
- filename: ewchain-io-data-api-openapi.yml
  format: yaml
  label: ewchain.io Data API
  slug: ewchain-io-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ewchain-io/openapi/ewchain-io-data-api-openapi.yml
- filename: ewchain-io-health-api-openapi.yml
  format: yaml
  label: ewchain.io Health API
  slug: ewchain-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ewchain-io/openapi/ewchain-io-health-api-openapi.yml
- filename: ewchain-io-mcp-api-openapi.yml
  format: yaml
  label: ewchain.io MCP API
  slug: ewchain-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ewchain-io/openapi/ewchain-io-mcp-api-openapi.yml
- filename: ewchain-io-oauth-api-openapi.yml
  format: yaml
  label: ewchain.io OAuth API
  slug: ewchain-io-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ewchain-io/openapi/ewchain-io-oauth-api-openapi.yml
- filename: ewchain-io-safc-v1-api-openapi.yml
  format: yaml
  label: ewchain.io SAFc v1 API
  slug: ewchain-io-safc-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ewchain-io/openapi/ewchain-io-safc-v1-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: ewchain.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 10 05:02:51 2027 GMT
  host: ewchain.io
  hsts: true
  hsts_max_age: 31536000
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
name: ewchain.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ewchain.io, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=none).'
provider_name: ewchain.io
provider_slug: ewchain-io
slug: ewchain-io-domain-security
source_filename: ewchain-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ewchain.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 05:02:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ewchain.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ewchain-io/security/ewchain-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Energy
- Blockchain
- Web3
- Staking
- Tokenomics
- Sustainability
- MCP
- Open Data
---
