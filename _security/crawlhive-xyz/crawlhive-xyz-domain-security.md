---
api_specs:
- filename: crawlhive-xyz-dev-api-openapi.yml
  format: yaml
  label: CrawlHive Dev API
  slug: crawlhive-xyz-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawlhive-xyz/openapi/crawlhive-xyz-dev-api-openapi.yml
- filename: crawlhive-xyz-operator-api-openapi.yml
  format: yaml
  label: CrawlHive Operator API
  slug: crawlhive-xyz-operator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawlhive-xyz/openapi/crawlhive-xyz-operator-api-openapi.yml
- filename: crawlhive-xyz-token-api-openapi.yml
  format: yaml
  label: CrawlHive Token API
  slug: crawlhive-xyz-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawlhive-xyz/openapi/crawlhive-xyz-token-api-openapi.yml
- filename: crawlhive-xyz-track-api-openapi.yml
  format: yaml
  label: CrawlHive Track API
  slug: crawlhive-xyz-track-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawlhive-xyz/openapi/crawlhive-xyz-track-api-openapi.yml
- filename: crawlhive-xyz-wallet-api-openapi.yml
  format: yaml
  label: CrawlHive Wallet API
  slug: crawlhive-xyz-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawlhive-xyz/openapi/crawlhive-xyz-wallet-api-openapi.yml
- filename: crawlhive-xyz-wallets-api-openapi.yml
  format: yaml
  label: CrawlHive Wallets API
  slug: crawlhive-xyz-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawlhive-xyz/openapi/crawlhive-xyz-wallets-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: crawlhive.xyz
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- host: crawlhive.xyz
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: CrawlHive Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CrawlHive, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: CrawlHive
provider_slug: crawlhive-xyz
slug: crawlhive-xyz-domain-security
source_filename: crawlhive-xyz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: crawlhive.xyz\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: crawlhive.xyz\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/crawlhive-xyz/security/crawlhive-xyz-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Company
- Cryptocurrency
- Memecoin
- Solana
- Security Scanning
- Web3
- MCP
- x402
- Telegram Bot
- Blockchain
---
