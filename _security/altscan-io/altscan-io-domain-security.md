---
api_specs:
- filename: altscan-io-addresses-api-openapi.yml
  format: yaml
  label: Altscan Addresses API
  slug: altscan-io-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altscan-io/openapi/altscan-io-addresses-api-openapi.yml
- filename: altscan-io-blocks-api-openapi.yml
  format: yaml
  label: Altscan Blocks API
  slug: altscan-io-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altscan-io/openapi/altscan-io-blocks-api-openapi.yml
- filename: altscan-io-bnbscan-com-rest-api-api-openapi.yml
  format: yaml
  label: Altscan BNBScan.com REST API
  slug: altscan-io-bnbscan-com-rest-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altscan-io/openapi/altscan-io-bnbscan-com-rest-api-api-openapi.yml
- filename: altscan-io-contracts-api-openapi.yml
  format: yaml
  label: Altscan Contracts API
  slug: altscan-io-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altscan-io/openapi/altscan-io-contracts-api-openapi.yml
- filename: altscan-io-ethscan-io-rest-api-api-openapi.yml
  format: yaml
  label: Altscan EthScan.io REST API
  slug: altscan-io-ethscan-io-rest-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altscan-io/openapi/altscan-io-ethscan-io-rest-api-api-openapi.yml
- filename: altscan-io-stats-api-openapi.yml
  format: yaml
  label: Altscan Stats API
  slug: altscan-io-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altscan-io/openapi/altscan-io-stats-api-openapi.yml
- filename: altscan-io-tokens-api-openapi.yml
  format: yaml
  label: Altscan Tokens API
  slug: altscan-io-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altscan-io/openapi/altscan-io-tokens-api-openapi.yml
- filename: altscan-io-transactions-api-openapi.yml
  format: yaml
  label: Altscan Transactions API
  slug: altscan-io-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altscan-io/openapi/altscan-io-transactions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: altscan.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  2 14:25:30 2027 GMT
  host: altscan.io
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
name: Altscan Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Altscan, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Altscan
provider_slug: altscan-io
slug: altscan-io-domain-security
source_filename: altscan-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: altscan.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 14:25:30 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: altscan.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/altscan-io/security/altscan-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Company
- Blockchain
- Block Explorer
- Ethereum
- BNB Chain
- Open Source
- Web3
- MCP
---
