---
api_specs:
- filename: refinitiv-eikon-asyncapi.yml
  format: yaml
  label: LSEG WebSocket API
  slug: lseg-websocket-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/refinitiv-eikon/asyncapi/refinitiv-eikon-asyncapi.yml
- filename: refinitiv-eikon-esg-api-openapi.yml
  format: yaml
  label: Refinitiv Eikon ESG API
  slug: refinitiv-eikon-esg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/refinitiv-eikon/openapi/refinitiv-eikon-esg-api-openapi.yml
- filename: refinitiv-eikon-extractions-api-openapi.yml
  format: yaml
  label: Refinitiv Eikon Extractions API
  slug: refinitiv-eikon-extractions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/refinitiv-eikon/openapi/refinitiv-eikon-extractions-api-openapi.yml
- filename: refinitiv-eikon-files-api-openapi.yml
  format: yaml
  label: Refinitiv Eikon Files API
  slug: refinitiv-eikon-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/refinitiv-eikon/openapi/refinitiv-eikon-files-api-openapi.yml
- filename: refinitiv-eikon-historical-pricing-api-openapi.yml
  format: yaml
  label: Refinitiv Eikon Historical Pricing API
  slug: refinitiv-eikon-historical-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/refinitiv-eikon/openapi/refinitiv-eikon-historical-pricing-api-openapi.yml
- filename: refinitiv-eikon-instrument-lists-api-openapi.yml
  format: yaml
  label: Refinitiv Eikon Instrument Lists API
  slug: refinitiv-eikon-instrument-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/refinitiv-eikon/openapi/refinitiv-eikon-instrument-lists-api-openapi.yml
- filename: refinitiv-eikon-jobs-api-openapi.yml
  format: yaml
  label: Refinitiv Eikon Jobs API
  slug: refinitiv-eikon-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/refinitiv-eikon/openapi/refinitiv-eikon-jobs-api-openapi.yml
- filename: refinitiv-eikon-news-api-openapi.yml
  format: yaml
  label: Refinitiv Eikon News API
  slug: refinitiv-eikon-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/refinitiv-eikon/openapi/refinitiv-eikon-news-api-openapi.yml
- filename: refinitiv-eikon-on-demand-extractions-api-openapi.yml
  format: yaml
  label: Refinitiv Eikon On-Demand Extractions API
  slug: refinitiv-eikon-on-demand-extractions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/refinitiv-eikon/openapi/refinitiv-eikon-on-demand-extractions-api-openapi.yml
- filename: refinitiv-eikon-report-templates-api-openapi.yml
  format: yaml
  label: Refinitiv Eikon Report Templates API
  slug: refinitiv-eikon-report-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/refinitiv-eikon/openapi/refinitiv-eikon-report-templates-api-openapi.yml
- filename: refinitiv-eikon-schedules-api-openapi.yml
  format: yaml
  label: Refinitiv Eikon Schedules API
  slug: refinitiv-eikon-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/refinitiv-eikon/openapi/refinitiv-eikon-schedules-api-openapi.yml
- filename: refinitiv-eikon-streaming-pricing-api-openapi.yml
  format: yaml
  label: Refinitiv Eikon Streaming Pricing API
  slug: refinitiv-eikon-streaming-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/refinitiv-eikon/openapi/refinitiv-eikon-streaming-pricing-api-openapi.yml
- filename: refinitiv-eikon-symbology-api-openapi.yml
  format: yaml
  label: Refinitiv Eikon Symbology API
  slug: refinitiv-eikon-symbology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/refinitiv-eikon/openapi/refinitiv-eikon-symbology-api-openapi.yml
- filename: refinitiv-eikon-authentication-api-openapi.yml
  format: yaml
  label: Refinitiv Eikon Authentication API
  slug: refinitiv-eikon-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/refinitiv-eikon/openapi/refinitiv-eikon-authentication-api-openapi.yml
- filename: refinitiv-eikon-search-api-openapi.yml
  format: yaml
  label: Refinitiv Eikon Search API
  slug: refinitiv-eikon-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/refinitiv-eikon/openapi/refinitiv-eikon-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: lseg.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - docusign
  - google
  - openai
  - postman
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: refinitiv.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - amazon-ses
  - google
  - microsoft
  - postman
  - salesforce
  - webex
hosts:
- cert_expires: Jun 27 23:59:59 2027 GMT
  host: developers.lseg.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr  6 23:59:59 2027 GMT
  host: www.lseg.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jun 20 23:59:59 2027 GMT
  host: api.refinitiv.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Refinitiv Eikon Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Refinitiv Eikon, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Refinitiv Eikon
provider_slug: refinitiv-eikon
slug: refinitiv-eikon-domain-security
source_filename: refinitiv-eikon-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developers.lseg.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 27 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.lseg.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  6 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.refinitiv.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 20 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: lseg.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - docusign\n  - google\n  - openai\n  - postman\n \
  \ mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: refinitiv.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - google\n  - microsoft\n  - postman\n  - salesforce\n  - webex\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/refinitiv-eikon/security/refinitiv-eikon-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Analytics
- Financial Data
- Financial News
- Market Data
- Real-Time Data
- Trading
- Real-Time
---
