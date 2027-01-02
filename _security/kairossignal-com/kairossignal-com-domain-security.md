---
api_specs:
- filename: kairossignal-com-brief-api-openapi.yml
  format: yaml
  label: kairossignal-com Brief API
  slug: kairossignal-com-brief-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kairossignal-com/openapi/kairossignal-com-brief-api-openapi.yml
- filename: kairossignal-com-credits-api-openapi.yml
  format: yaml
  label: kairossignal-com Credits API
  slug: kairossignal-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kairossignal-com/openapi/kairossignal-com-credits-api-openapi.yml
- filename: kairossignal-com-export-api-openapi.yml
  format: yaml
  label: kairossignal-com Export API
  slug: kairossignal-com-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kairossignal-com/openapi/kairossignal-com-export-api-openapi.yml
- filename: kairossignal-com-market-api-openapi.yml
  format: yaml
  label: kairossignal-com Market API
  slug: kairossignal-com-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kairossignal-com/openapi/kairossignal-com-market-api-openapi.yml
- filename: kairossignal-com-mcp-api-openapi.yml
  format: yaml
  label: kairossignal-com MCP API
  slug: kairossignal-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kairossignal-com/openapi/kairossignal-com-mcp-api-openapi.yml
- filename: kairossignal-com-network-api-openapi.yml
  format: yaml
  label: kairossignal-com Network API
  slug: kairossignal-com-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kairossignal-com/openapi/kairossignal-com-network-api-openapi.yml
- filename: kairossignal-com-networks-api-openapi.yml
  format: yaml
  label: kairossignal-com Networks API
  slug: kairossignal-com-networks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kairossignal-com/openapi/kairossignal-com-networks-api-openapi.yml
- filename: kairossignal-com-provenance-api-openapi.yml
  format: yaml
  label: kairossignal-com Provenance API
  slug: kairossignal-com-provenance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kairossignal-com/openapi/kairossignal-com-provenance-api-openapi.yml
- filename: kairossignal-com-revenue-api-openapi.yml
  format: yaml
  label: kairossignal-com Revenue API
  slug: kairossignal-com-revenue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kairossignal-com/openapi/kairossignal-com-revenue-api-openapi.yml
- filename: kairossignal-com-supply-api-openapi.yml
  format: yaml
  label: kairossignal-com Supply API
  slug: kairossignal-com-supply-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kairossignal-com/openapi/kairossignal-com-supply-api-openapi.yml
- filename: kairossignal-com-try-api-openapi.yml
  format: yaml
  label: kairossignal-com Try API
  slug: kairossignal-com-try-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kairossignal-com/openapi/kairossignal-com-try-api-openapi.yml
- filename: kairossignal-com-x402-api-openapi.yml
  format: yaml
  label: kairossignal-com X402 API
  slug: kairossignal-com-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kairossignal-com/openapi/kairossignal-com-x402-api-openapi.yml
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
  domain: kairossignal.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 15:35:57 2027 GMT
  host: kairossignal.com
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
name: kairossignal-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for kairossignal-com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: kairossignal-com
provider_slug: kairossignal-com
slug: kairossignal-com-domain-security
source_filename: kairossignal-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kairossignal.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 15:35:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: kairossignal.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kairossignal-com/security/kairossignal-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- DePIN
- Data API
- Cryptocurrency
- Telemetry
- Analytics
---
