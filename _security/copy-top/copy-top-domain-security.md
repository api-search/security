---
api_specs:
- filename: copy-top-account-api-openapi.yml
  format: yaml
  label: copy.top Account API
  slug: copy-top-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copy-top/openapi/copy-top-account-api-openapi.yml
- filename: copy-top-agent-api-openapi.yml
  format: yaml
  label: copy.top Agent API
  slug: copy-top-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copy-top/openapi/copy-top-agent-api-openapi.yml
- filename: copy-top-coins-api-openapi.yml
  format: yaml
  label: copy.top Coins API
  slug: copy-top-coins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copy-top/openapi/copy-top-coins-api-openapi.yml
- filename: copy-top-feed-api-openapi.yml
  format: yaml
  label: copy.top Feed API
  slug: copy-top-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copy-top/openapi/copy-top-feed-api-openapi.yml
- filename: copy-top-hyperliquid-api-openapi.yml
  format: yaml
  label: copy.top Hyperliquid API
  slug: copy-top-hyperliquid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copy-top/openapi/copy-top-hyperliquid-api-openapi.yml
- filename: copy-top-signals-api-openapi.yml
  format: yaml
  label: copy.top Signals API
  slug: copy-top-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copy-top/openapi/copy-top-signals-api-openapi.yml
- filename: copy-top-traders-api-openapi.yml
  format: yaml
  label: copy.top Traders API
  slug: copy-top-traders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/copy-top/openapi/copy-top-traders-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: copy.top
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 26 15:10:32 2027 GMT
  host: copy.top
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
name: copy.top Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for copy.top, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: copy.top
provider_slug: copy-top
slug: copy-top-domain-security
source_filename: copy-top-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: copy.top\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 15:10:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: copy.top\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/copy-top/security/copy-top-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cryptocurrency
- Copy Trading
- Trading Data
- Solana
- Hyperliquid
- Leaderboards
- MCP
- Blockchain
---
