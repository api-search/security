---
api_specs:
- filename: pokewallet-io-games-api-openapi.yml
  format: yaml
  label: PokéWallet Games API
  slug: pokewallet-io-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokewallet-io/openapi/pokewallet-io-games-api-openapi.yml
- filename: pokewallet-io-meta-api-openapi.yml
  format: yaml
  label: PokéWallet Meta API
  slug: pokewallet-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokewallet-io/openapi/pokewallet-io-meta-api-openapi.yml
- filename: pokewallet-io-onepiece-api-openapi.yml
  format: yaml
  label: PokéWallet Onepiece API
  slug: pokewallet-io-onepiece-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokewallet-io/openapi/pokewallet-io-onepiece-api-openapi.yml
- filename: pokewallet-io-pokemon-api-openapi.yml
  format: yaml
  label: PokéWallet Pokemon API
  slug: pokewallet-io-pokemon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pokewallet-io/openapi/pokewallet-io-pokemon-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pokewallet.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  6 16:09:23 2027 GMT
  host: pokewallet.io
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
name: PokéWallet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PokéWallet, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: PokéWallet
provider_slug: pokewallet-io
slug: pokewallet-io-domain-security
source_filename: pokewallet-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pokewallet.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 16:09:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: pokewallet.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pokewallet-io/security/pokewallet-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Trading Cards
- Pokemon
- Pricing Data
- Collectibles
- Games
- MCP
- Market Data
---
