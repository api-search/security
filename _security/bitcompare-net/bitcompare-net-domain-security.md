---
api_specs:
- filename: bitcompare-net-benchmarks-api-openapi.yml
  format: yaml
  label: Bitcompare Benchmarks API
  slug: bitcompare-net-benchmarks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitcompare-net/openapi/bitcompare-net-benchmarks-api-openapi.yml
- filename: bitcompare-net-coins-api-openapi.yml
  format: yaml
  label: Bitcompare Coins API
  slug: bitcompare-net-coins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitcompare-net/openapi/bitcompare-net-coins-api-openapi.yml
- filename: bitcompare-net-earn-api-openapi.yml
  format: yaml
  label: Bitcompare Earn API
  slug: bitcompare-net-earn-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitcompare-net/openapi/bitcompare-net-earn-api-openapi.yml
- filename: bitcompare-net-market-api-openapi.yml
  format: yaml
  label: Bitcompare Market API
  slug: bitcompare-net-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitcompare-net/openapi/bitcompare-net-market-api-openapi.yml
- filename: bitcompare-net-mcp-api-openapi.yml
  format: yaml
  label: Bitcompare MCP API
  slug: bitcompare-net-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitcompare-net/openapi/bitcompare-net-mcp-api-openapi.yml
- filename: bitcompare-net-prices-api-openapi.yml
  format: yaml
  label: Bitcompare Prices API
  slug: bitcompare-net-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitcompare-net/openapi/bitcompare-net-prices-api-openapi.yml
- filename: bitcompare-net-rates-api-openapi.yml
  format: yaml
  label: Bitcompare Rates API
  slug: bitcompare-net-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitcompare-net/openapi/bitcompare-net-rates-api-openapi.yml
- filename: bitcompare-net-stablecoins-api-openapi.yml
  format: yaml
  label: Bitcompare Stablecoins API
  slug: bitcompare-net-stablecoins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitcompare-net/openapi/bitcompare-net-stablecoins-api-openapi.yml
- filename: bitcompare-net-symbols-api-openapi.yml
  format: yaml
  label: Bitcompare Symbols API
  slug: bitcompare-net-symbols-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitcompare-net/openapi/bitcompare-net-symbols-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bitcompare.net
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 15:48:42 2027 GMT
  host: bitcompare.net
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 15:48:42 2027 GMT
  host: docs.bitcompare.net
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 03:34:25 2027 GMT
  host: api.bitcompare.net
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Bitcompare Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bitcompare, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Bitcompare
provider_slug: bitcompare-net
slug: bitcompare-net-domain-security
source_filename: bitcompare-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bitcompare.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 15:48:42 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.bitcompare.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 15:48:42 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.bitcompare.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 03:34:25 2027 GMT\n  hsts: null\ndomains:\n- domain: bitcompare.net\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bitcompare-net/security/bitcompare-net-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cryptocurrency
- Finance
- Data
- Yield
---
