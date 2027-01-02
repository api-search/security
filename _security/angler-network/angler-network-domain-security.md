---
api_specs:
- filename: angler-network-account-api-openapi.yml
  format: yaml
  label: Angler Network Account API
  slug: angler-network-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angler-network/openapi/angler-network-account-api-openapi.yml
- filename: angler-network-account-feeds-api-openapi.yml
  format: yaml
  label: Angler Network Account Feeds API
  slug: angler-network-account-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angler-network/openapi/angler-network-account-feeds-api-openapi.yml
- filename: angler-network-account-webhooks-api-openapi.yml
  format: yaml
  label: Angler Network Account Webhooks API
  slug: angler-network-account-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angler-network/openapi/angler-network-account-webhooks-api-openapi.yml
- filename: angler-network-auth-api-openapi.yml
  format: yaml
  label: Angler Network Auth API
  slug: angler-network-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angler-network/openapi/angler-network-auth-api-openapi.yml
- filename: angler-network-coins-api-openapi.yml
  format: yaml
  label: Angler Network Coins API
  slug: angler-network-coins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angler-network/openapi/angler-network-coins-api-openapi.yml
- filename: angler-network-docs-api-openapi.yml
  format: yaml
  label: Angler Network Docs API
  slug: angler-network-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angler-network/openapi/angler-network-docs-api-openapi.yml
- filename: angler-network-health-api-openapi.yml
  format: yaml
  label: Angler Network Health API
  slug: angler-network-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angler-network/openapi/angler-network-health-api-openapi.yml
- filename: angler-network-news-api-openapi.yml
  format: yaml
  label: Angler Network News API
  slug: angler-network-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angler-network/openapi/angler-network-news-api-openapi.yml
- filename: angler-network-prices-api-openapi.yml
  format: yaml
  label: Angler Network Prices API
  slug: angler-network-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angler-network/openapi/angler-network-prices-api-openapi.yml
- filename: angler-network-sources-api-openapi.yml
  format: yaml
  label: Angler Network Sources API
  slug: angler-network-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angler-network/openapi/angler-network-sources-api-openapi.yml
- filename: angler-network-subdomain-watch-api-openapi.yml
  format: yaml
  label: Angler Network Subdomain Watch API
  slug: angler-network-subdomain-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angler-network/openapi/angler-network-subdomain-watch-api-openapi.yml
- filename: angler-network-ws-api-openapi.yml
  format: yaml
  label: Angler Network Ws API
  slug: angler-network-ws-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angler-network/openapi/angler-network-ws-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: angler.network
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 20 08:39:01 2027 GMT
  host: angler.network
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
name: Angler Network Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Angler Network, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Angler Network
provider_slug: angler-network
slug: angler-network-domain-security
source_filename: angler-network-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: angler.network\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 08:39:01 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: angler.network\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/angler-network/security/angler-network-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- News
- Financial Data
- Cryptocurrency
- Market Data
- Sentiment Analysis
- MCP
- WebSocket
- Webhook
---
