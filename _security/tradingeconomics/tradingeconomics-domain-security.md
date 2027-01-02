---
api_specs:
- filename: tradingeconomics-asyncapi.yml
  format: yaml
  label: Trading Economics Streaming API
  slug: tradingeconomics-streaming-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/tradingeconomics/asyncapi/tradingeconomics-asyncapi.yml
- filename: tradingeconomics-economic-calendar-api-openapi.yml
  format: yaml
  label: Trading Economics Economic Calendar API
  slug: tradingeconomics-economic-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingeconomics/openapi/tradingeconomics-economic-calendar-api-openapi.yml
- filename: tradingeconomics-financials-api-openapi.yml
  format: yaml
  label: Trading Economics Financials API
  slug: tradingeconomics-financials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingeconomics/openapi/tradingeconomics-financials-api-openapi.yml
- filename: tradingeconomics-forecasts-api-openapi.yml
  format: yaml
  label: Trading Economics Forecasts API
  slug: tradingeconomics-forecasts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingeconomics/openapi/tradingeconomics-forecasts-api-openapi.yml
- filename: tradingeconomics-historical-api-openapi.yml
  format: yaml
  label: Trading Economics Historical API
  slug: tradingeconomics-historical-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingeconomics/openapi/tradingeconomics-historical-api-openapi.yml
- filename: tradingeconomics-indicators-api-openapi.yml
  format: yaml
  label: Trading Economics Indicators API
  slug: tradingeconomics-indicators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingeconomics/openapi/tradingeconomics-indicators-api-openapi.yml
- filename: tradingeconomics-markets-api-openapi.yml
  format: yaml
  label: Trading Economics Markets API
  slug: tradingeconomics-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingeconomics/openapi/tradingeconomics-markets-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-12'
    published: false
  dnssec: false
  domain: tradingeconomics.com
  spf: true
hosts:
- cert_expires: May 27 09:40:21 2027 GMT
  host: tradingeconomics.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 25 03:06:18 2027 GMT
  host: docs.tradingeconomics.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: May 27 13:34:11 2027 GMT
  host: stream.tradingeconomics.com
  hsts: null
  https: true
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Trading Economics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Trading Economics, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Trading Economics
provider_slug: tradingeconomics
slug: tradingeconomics-domain-security
source_filename: tradingeconomics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tradingeconomics.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 27 09:40:21 2027 GMT\n  hsts: null\n- host: docs.tradingeconomics.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 03:06:18 2027 GMT\n  hsts: false\n- host: stream.tradingeconomics.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 27 13:34:11 2027 GMT\n  hsts: null\ndomains:\n- domain: tradingeconomics.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-12'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tradingeconomics/security/tradingeconomics-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Economic Indicators
- Interest Rates
- Macroeconomics
- Financial Data
- Economic Calendar
- Forecast
- Markets
- Real-Time
---
