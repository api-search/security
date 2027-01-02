---
api_specs:
- filename: goat-lighthouse-site-catalysts-api-openapi.yml
  format: yaml
  label: Market News API Catalysts API
  slug: goat-lighthouse-site-catalysts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goat-lighthouse-site/openapi/goat-lighthouse-site-catalysts-api-openapi.yml
- filename: goat-lighthouse-site-coins-api-openapi.yml
  format: yaml
  label: Market News API Coins API
  slug: goat-lighthouse-site-coins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goat-lighthouse-site/openapi/goat-lighthouse-site-coins-api-openapi.yml
- filename: goat-lighthouse-site-free-api-openapi.yml
  format: yaml
  label: Market News API Free API
  slug: goat-lighthouse-site-free-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goat-lighthouse-site/openapi/goat-lighthouse-site-free-api-openapi.yml
- filename: goat-lighthouse-site-health-api-openapi.yml
  format: yaml
  label: Market News API Health API
  slug: goat-lighthouse-site-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goat-lighthouse-site/openapi/goat-lighthouse-site-health-api-openapi.yml
- filename: goat-lighthouse-site-news-api-openapi.yml
  format: yaml
  label: Market News API News API
  slug: goat-lighthouse-site-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goat-lighthouse-site/openapi/goat-lighthouse-site-news-api-openapi.yml
- filename: goat-lighthouse-site-pass-api-openapi.yml
  format: yaml
  label: Market News API Pass API
  slug: goat-lighthouse-site-pass-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goat-lighthouse-site/openapi/goat-lighthouse-site-pass-api-openapi.yml
- filename: goat-lighthouse-site-streaming-api-openapi.yml
  format: yaml
  label: Market News API Streaming API
  slug: goat-lighthouse-site-streaming-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goat-lighthouse-site/openapi/goat-lighthouse-site-streaming-api-openapi.yml
- filename: goat-lighthouse-site-verification-api-openapi.yml
  format: yaml
  label: Market News API Verification API
  slug: goat-lighthouse-site-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goat-lighthouse-site/openapi/goat-lighthouse-site-verification-api-openapi.yml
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
  domain: goat-lighthouse.site
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 11 08:09:00 2027 GMT
  host: goat-lighthouse.site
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Market News API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Market News API, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Market News API
provider_slug: goat-lighthouse-site
slug: goat-lighthouse-site-domain-security
source_filename: goat-lighthouse-site-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: goat-lighthouse.site\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 08:09:00 2027 GMT\n  hsts: false\ndomains:\n- domain: goat-lighthouse.site\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/goat-lighthouse-site/security/goat-lighthouse-site-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- News
- Cryptocurrency
- Market Data
- Financial News
- Sentiment Analysis
- x402
- MCP
- Binance
---
