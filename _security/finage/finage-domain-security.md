---
api_specs:
- filename: finage-websocket-asyncapi.yml
  format: yaml
  label: Finage WebSocket Market Data Stream
  slug: finage-websocket-market-data-stream
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/finage/asyncapi/finage-websocket-asyncapi.yml
- filename: finage-bonds-api-openapi.yml
  format: yaml
  label: Finage Bonds API
  slug: finage-bonds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finage/openapi/finage-bonds-api-openapi.yml
- filename: finage-canadian-stocks-api-openapi.yml
  format: yaml
  label: Finage Canadian Stocks API
  slug: finage-canadian-stocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finage/openapi/finage-canadian-stocks-api-openapi.yml
- filename: finage-crypto-api-openapi.yml
  format: yaml
  label: Finage Crypto API
  slug: finage-crypto-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finage/openapi/finage-crypto-api-openapi.yml
- filename: finage-forex-api-openapi.yml
  format: yaml
  label: Finage Forex API
  slug: finage-forex-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finage/openapi/finage-forex-api-openapi.yml
- filename: finage-fundamentals-api-openapi.yml
  format: yaml
  label: Finage Fundamentals API
  slug: finage-fundamentals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finage/openapi/finage-fundamentals-api-openapi.yml
- filename: finage-indian-stocks-api-openapi.yml
  format: yaml
  label: Finage Indian Stocks API
  slug: finage-indian-stocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finage/openapi/finage-indian-stocks-api-openapi.yml
- filename: finage-indices-api-openapi.yml
  format: yaml
  label: Finage Indices API
  slug: finage-indices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finage/openapi/finage-indices-api-openapi.yml
- filename: finage-russian-stocks-api-openapi.yml
  format: yaml
  label: Finage Russian Stocks API
  slug: finage-russian-stocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finage/openapi/finage-russian-stocks-api-openapi.yml
- filename: finage-uk-stocks-api-openapi.yml
  format: yaml
  label: Finage UK Stocks API
  slug: finage-uk-stocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finage/openapi/finage-uk-stocks-api-openapi.yml
- filename: finage-us-stocks-api-openapi.yml
  format: yaml
  label: Finage US Stocks API
  slug: finage-us-stocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finage/openapi/finage-us-stocks-api-openapi.yml
- filename: finage-etfs-api-openapi.yml
  format: yaml
  label: Finage ET Fs API
  slug: finage-etfs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finage/openapi/finage-etfs-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: finage.co.uk
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 20 23:59:59 2027 GMT
  host: finage.co.uk
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 23:59:59 2027 GMT
  host: moon.finage.co.uk
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 23 23:59:59 2027 GMT
  host: api.finage.co.uk
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Finage Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Finage, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Finage
provider_slug: finage
slug: finage-domain-security
source_filename: finage-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: finage.co.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 23:59:59 2027 GMT\n  hsts: false\n- host: moon.finage.co.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 23:59:59 2027 GMT\n  hsts: false\n- host: api.finage.co.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 23 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: finage.co.uk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/finage/security/finage-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Finance
- Market Data
- Stocks
- Foreign Exchange
- Cryptocurrency
- ETFs
- Indices
- Fundamentals
- Real-Time Data
- Public APIs
- Real-Time
---
