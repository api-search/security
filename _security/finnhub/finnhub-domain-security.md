---
api_specs:
- filename: finnhub-default-api-openapi.yml
  format: yaml
  label: Finnhub Default API
  slug: finnhub-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finnhub/openapi/finnhub-default-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: finnhub.io
  spf: true
hosts:
- cert_expires: Feb 11 03:37:27 2027 GMT
  host: finnhub.io
  hsts: null
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Finnhub Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Finnhub, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Finnhub
provider_slug: finnhub
slug: finnhub-domain-security
source_filename: finnhub-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: finnhub.io\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 11 03:37:27 2027 GMT\n  hsts: null\ndomains:\n- domain: finnhub.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/finnhub/security/finnhub-domain-security.yml
summary_line: TLSv1.2
tags:
- Finance
- Market Data
- Stocks
- Foreign Exchange
- Cryptocurrency
- Fundamentals
- News
- WebSocket
- Real-Time
- Financial Data
---
