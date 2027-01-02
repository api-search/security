---
api_specs:
- filename: scanhood-xyz-bots-api-openapi.yml
  format: yaml
  label: ScanHood Bots API
  slug: scanhood-xyz-bots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanhood-xyz/openapi/scanhood-xyz-bots-api-openapi.yml
- filename: scanhood-xyz-bridge-quote-api-openapi.yml
  format: yaml
  label: ScanHood Bridge Quote API
  slug: scanhood-xyz-bridge-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanhood-xyz/openapi/scanhood-xyz-bridge-quote-api-openapi.yml
- filename: scanhood-xyz-launch-api-openapi.yml
  format: yaml
  label: ScanHood Launch API
  slug: scanhood-xyz-launch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanhood-xyz/openapi/scanhood-xyz-launch-api-openapi.yml
- filename: scanhood-xyz-mcp-api-openapi.yml
  format: yaml
  label: ScanHood MCP API
  slug: scanhood-xyz-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanhood-xyz/openapi/scanhood-xyz-mcp-api-openapi.yml
- filename: scanhood-xyz-ohlcv-api-openapi.yml
  format: yaml
  label: ScanHood Ohlcv API
  slug: scanhood-xyz-ohlcv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanhood-xyz/openapi/scanhood-xyz-ohlcv-api-openapi.yml
- filename: scanhood-xyz-quote-api-openapi.yml
  format: yaml
  label: ScanHood Quote API
  slug: scanhood-xyz-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanhood-xyz/openapi/scanhood-xyz-quote-api-openapi.yml
- filename: scanhood-xyz-scan-api-openapi.yml
  format: yaml
  label: ScanHood Scan API
  slug: scanhood-xyz-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanhood-xyz/openapi/scanhood-xyz-scan-api-openapi.yml
- filename: scanhood-xyz-search-api-openapi.yml
  format: yaml
  label: ScanHood Search API
  slug: scanhood-xyz-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanhood-xyz/openapi/scanhood-xyz-search-api-openapi.yml
- filename: scanhood-xyz-stockback-api-openapi.yml
  format: yaml
  label: ScanHood Stockback API
  slug: scanhood-xyz-stockback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanhood-xyz/openapi/scanhood-xyz-stockback-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: scanhood.xyz
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 04:53:31 2027 GMT
  host: scanhood.xyz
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
name: ScanHood Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ScanHood, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: ScanHood
provider_slug: scanhood-xyz
slug: scanhood-xyz-domain-security
source_filename: scanhood-xyz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scanhood.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 04:53:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: scanhood.xyz\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scanhood-xyz/security/scanhood-xyz-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Honeypot Checker
- Rug Scanner
- Token Screener
- Launchpad
---
