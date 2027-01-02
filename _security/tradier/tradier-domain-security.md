---
api_specs:
- filename: tradier-asyncapi.yml
  format: yaml
  label: Tradier Streaming API
  slug: streaming-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/tradier/asyncapi/tradier-asyncapi.yml
- filename: tradier-accounts-api-openapi.yml
  format: yaml
  label: Tradier Accounts API
  slug: tradier-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradier/openapi/tradier-accounts-api-openapi.yml
- filename: tradier-market-data-api-openapi.yml
  format: yaml
  label: Tradier Market Data API
  slug: tradier-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradier/openapi/tradier-market-data-api-openapi.yml
- filename: tradier-options-api-openapi.yml
  format: yaml
  label: Tradier Options API
  slug: tradier-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradier/openapi/tradier-options-api-openapi.yml
- filename: tradier-streaming-api-openapi.yml
  format: yaml
  label: Tradier Streaming API
  slug: tradier-streaming-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradier/openapi/tradier-streaming-api-openapi.yml
- filename: tradier-trading-api-openapi.yml
  format: yaml
  label: Tradier Trading API
  slug: tradier-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradier/openapi/tradier-trading-api-openapi.yml
- filename: tradier-user-api-openapi.yml
  format: yaml
  label: Tradier User API
  slug: tradier-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradier/openapi/tradier-user-api-openapi.yml
- filename: tradier-watchlists-api-openapi.yml
  format: yaml
  label: Tradier Watchlists API
  slug: tradier-watchlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradier/openapi/tradier-watchlists-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tradier.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Mar  6 23:59:59 2027 GMT
  host: tradier.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 10:15:28 2027 GMT
  host: docs.tradier.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 23:59:59 2027 GMT
  host: api.tradier.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Tradier Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tradier, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Tradier
provider_slug: tradier
slug: tradier-domain-security
source_filename: tradier-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tradier.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.tradier.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 10:15:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.tradier.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  6 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tradier.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/tradier/security/tradier-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fintech
- Trading
- Stocks
- Options
- Brokerage
- Streaming
- Real-Time
- Investing
- Financial Services
---
