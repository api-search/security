---
api_specs:
- filename: tickerdb-com-x402-api-openapi.yml
  format: yaml
  label: TickerDB X402 API
  slug: tickerdb-com-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerdb-com/openapi/tickerdb-com-x402-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: true
  domain: tickerdb.com
  spf: true
hosts:
- cert_expires: Jan 19 04:46:04 2027 GMT
  host: tickerdb.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TickerDB Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TickerDB, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: TickerDB
provider_slug: tickerdb-com
slug: tickerdb-com-domain-security
source_filename: tickerdb-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tickerdb.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 04:46:04 2027 GMT\n  hsts: false\ndomains:\n- domain: tickerdb.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tickerdb-com/security/tickerdb-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Finance
- Artificial Intelligence
- Market Data
- Stocks
- Cryptocurrency
---
