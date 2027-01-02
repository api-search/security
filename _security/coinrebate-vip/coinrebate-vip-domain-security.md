---
api_specs:
- filename: coinrebate-vip-agent-route-api-openapi.yml
  format: yaml
  label: CoinRebate Agent Route API
  slug: coinrebate-vip-agent-route-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinrebate-vip/openapi/coinrebate-vip-agent-route-api-openapi.yml
- filename: coinrebate-vip-ai-stats-api-openapi.yml
  format: yaml
  label: CoinRebate Ai Stats API
  slug: coinrebate-vip-ai-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinrebate-vip/openapi/coinrebate-vip-ai-stats-api-openapi.yml
- filename: coinrebate-vip-guides-search-api-openapi.yml
  format: yaml
  label: CoinRebate Guides Search API
  slug: coinrebate-vip-guides-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinrebate-vip/openapi/coinrebate-vip-guides-search-api-openapi.yml
- filename: coinrebate-vip-health-api-openapi.yml
  format: yaml
  label: CoinRebate Health API
  slug: coinrebate-vip-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinrebate-vip/openapi/coinrebate-vip-health-api-openapi.yml
- filename: coinrebate-vip-link-evidence-api-openapi.yml
  format: yaml
  label: CoinRebate Link Evidence API
  slug: coinrebate-vip-link-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinrebate-vip/openapi/coinrebate-vip-link-evidence-api-openapi.yml
- filename: coinrebate-vip-perp-stats-api-openapi.yml
  format: yaml
  label: CoinRebate Perp Stats API
  slug: coinrebate-vip-perp-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinrebate-vip/openapi/coinrebate-vip-perp-stats-api-openapi.yml
- filename: coinrebate-vip-referral-check-api-openapi.yml
  format: yaml
  label: CoinRebate Referral Check API
  slug: coinrebate-vip-referral-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinrebate-vip/openapi/coinrebate-vip-referral-check-api-openapi.yml
- filename: coinrebate-vip-tradfi-perps-api-openapi.yml
  format: yaml
  label: CoinRebate Tradfi Perps API
  slug: coinrebate-vip-tradfi-perps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinrebate-vip/openapi/coinrebate-vip-tradfi-perps-api-openapi.yml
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
  domain: coinrebate.vip
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 26 11:28:39 2027 GMT
  host: coinrebate.vip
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
- cert_expires: Feb 26 11:28:39 2027 GMT
  host: www.coinrebate.vip
  hsts: false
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: CoinRebate Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CoinRebate, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: CoinRebate
provider_slug: coinrebate-vip
slug: coinrebate-vip-domain-security
source_filename: coinrebate-vip-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: coinrebate.vip\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 11:28:39 2027 GMT\n  hsts: null\n- host: www.coinrebate.vip\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 11:28:39 2027 GMT\n  hsts: false\ndomains:\n- domain: coinrebate.vip\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/coinrebate-vip/security/coinrebate-vip-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Cryptocurrency
- Finance
- Rebate
- Exchange
- Affiliates
---
