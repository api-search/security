---
api_specs:
- filename: pnl-social-calls-api-openapi.yml
  format: yaml
  label: PNL Calls API
  slug: pnl-social-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pnl-social/openapi/pnl-social-calls-api-openapi.yml
- filename: pnl-social-candles-api-openapi.yml
  format: yaml
  label: PNL Candles API
  slug: pnl-social-candles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pnl-social/openapi/pnl-social-candles-api-openapi.yml
- filename: pnl-social-clans-api-openapi.yml
  format: yaml
  label: PNL Clans API
  slug: pnl-social-clans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pnl-social/openapi/pnl-social-clans-api-openapi.yml
- filename: pnl-social-hyperliquid-api-openapi.yml
  format: yaml
  label: PNL Hyperliquid API
  slug: pnl-social-hyperliquid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pnl-social/openapi/pnl-social-hyperliquid-api-openapi.yml
- filename: pnl-social-launches-api-openapi.yml
  format: yaml
  label: PNL Launches API
  slug: pnl-social-launches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pnl-social/openapi/pnl-social-launches-api-openapi.yml
- filename: pnl-social-launchpads-api-openapi.yml
  format: yaml
  label: PNL Launchpads API
  slug: pnl-social-launchpads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pnl-social/openapi/pnl-social-launchpads-api-openapi.yml
- filename: pnl-social-memecoins-api-openapi.yml
  format: yaml
  label: PNL Memecoins API
  slug: pnl-social-memecoins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pnl-social/openapi/pnl-social-memecoins-api-openapi.yml
- filename: pnl-social-mindshare-api-openapi.yml
  format: yaml
  label: PNL Mindshare API
  slug: pnl-social-mindshare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pnl-social/openapi/pnl-social-mindshare-api-openapi.yml
- filename: pnl-social-perps-api-openapi.yml
  format: yaml
  label: PNL Perps API
  slug: pnl-social-perps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pnl-social/openapi/pnl-social-perps-api-openapi.yml
- filename: pnl-social-prices-api-openapi.yml
  format: yaml
  label: PNL Prices API
  slug: pnl-social-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pnl-social/openapi/pnl-social-prices-api-openapi.yml
- filename: pnl-social-solana-api-openapi.yml
  format: yaml
  label: PNL Solana API
  slug: pnl-social-solana-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pnl-social/openapi/pnl-social-solana-api-openapi.yml
- filename: pnl-social-theses-api-openapi.yml
  format: yaml
  label: PNL Theses API
  slug: pnl-social-theses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pnl-social/openapi/pnl-social-theses-api-openapi.yml
- filename: pnl-social-traders-api-openapi.yml
  format: yaml
  label: PNL Traders API
  slug: pnl-social-traders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pnl-social/openapi/pnl-social-traders-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pnl.social
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 21 05:58:18 2027 GMT
  host: pnl.social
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
name: PNL Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PNL, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: PNL
provider_slug: pnl-social
slug: pnl-social-domain-security
source_filename: pnl-social-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pnl.social\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 05:58:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pnl.social\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pnl-social/security/pnl-social-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cryptocurrency
- Trading
- Onchain
- Data
---
