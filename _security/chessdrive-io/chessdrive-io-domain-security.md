---
api_specs:
- filename: chessdrive-io-balance-api-openapi.yml
  format: yaml
  label: ChessDrive Balance API
  slug: chessdrive-io-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chessdrive-io/openapi/chessdrive-io-balance-api-openapi.yml
- filename: chessdrive-io-embed-api-openapi.yml
  format: yaml
  label: ChessDrive Embed API
  slug: chessdrive-io-embed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chessdrive-io/openapi/chessdrive-io-embed-api-openapi.yml
- filename: chessdrive-io-engine-api-openapi.yml
  format: yaml
  label: ChessDrive Engine API
  slug: chessdrive-io-engine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chessdrive-io/openapi/chessdrive-io-engine-api-openapi.yml
- filename: chessdrive-io-generate-api-openapi.yml
  format: yaml
  label: ChessDrive Generate API
  slug: chessdrive-io-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chessdrive-io/openapi/chessdrive-io-generate-api-openapi.yml
- filename: chessdrive-io-models-api-openapi.yml
  format: yaml
  label: ChessDrive Models API
  slug: chessdrive-io-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chessdrive-io/openapi/chessdrive-io-models-api-openapi.yml
- filename: chessdrive-io-search-api-openapi.yml
  format: yaml
  label: ChessDrive Search API
  slug: chessdrive-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chessdrive-io/openapi/chessdrive-io-search-api-openapi.yml
- filename: chessdrive-io-study-keys-api-openapi.yml
  format: yaml
  label: ChessDrive Study keys API
  slug: chessdrive-io-study-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chessdrive-io/openapi/chessdrive-io-study-keys-api-openapi.yml
- filename: chessdrive-io-usage-api-openapi.yml
  format: yaml
  label: ChessDrive Usage API
  slug: chessdrive-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chessdrive-io/openapi/chessdrive-io-usage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: chessdrive.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Feb 21 14:53:24 2027 GMT
  host: chessdrive.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ChessDrive Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ChessDrive, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ChessDrive
provider_slug: chessdrive-io
slug: chessdrive-io-domain-security
source_filename: chessdrive-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: chessdrive.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 14:53:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: chessdrive.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/chessdrive-io/security/chessdrive-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Chess
- Artificial Intelligence
- LLM
- Embeddings
- Game Analysis
- MCP
- Developer Tools
---
