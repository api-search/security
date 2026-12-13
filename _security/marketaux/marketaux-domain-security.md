---
api_specs:
- filename: marketaux-entities-api-openapi.yml
  format: yaml
  label: MarketAux Entities API
  slug: marketaux-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketaux/openapi/marketaux-entities-api-openapi.yml
- filename: marketaux-news-api-openapi.yml
  format: yaml
  label: MarketAux News API
  slug: marketaux-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketaux/openapi/marketaux-news-api-openapi.yml
- filename: marketaux-sources-api-openapi.yml
  format: yaml
  label: MarketAux Sources API
  slug: marketaux-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketaux/openapi/marketaux-sources-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: true
  domain: marketaux.com
  spf: true
hosts:
- cert_expires: Jan 30 06:43:05 2027 GMT
  host: www.marketaux.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 30 06:43:05 2027 GMT
  host: api.marketaux.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: MarketAux Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MarketAux, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: MarketAux
provider_slug: marketaux
slug: marketaux-domain-security
source_filename: marketaux-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.marketaux.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 06:43:05 2027 GMT\n  hsts: false\n- host: api.marketaux.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 06:43:05 2027 GMT\n  hsts: null\ndomains:\n- domain: marketaux.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/marketaux/security/marketaux-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- News
- Financial News
- Stock Market
- Sentiment Analysis
- Market Data
- Entity Recognition
- Public APIs
---
