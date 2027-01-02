---
api_specs:
- filename: twmarketdata-com-capital-flow-api-openapi.yml
  format: yaml
  label: twmarketdata-com Capital Flow API
  slug: twmarketdata-com-capital-flow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twmarketdata-com/openapi/twmarketdata-com-capital-flow-api-openapi.yml
- filename: twmarketdata-com-datasets-api-openapi.yml
  format: yaml
  label: twmarketdata-com Datasets API
  slug: twmarketdata-com-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twmarketdata-com/openapi/twmarketdata-com-datasets-api-openapi.yml
- filename: twmarketdata-com-fundamentals-api-openapi.yml
  format: yaml
  label: twmarketdata-com Fundamentals API
  slug: twmarketdata-com-fundamentals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twmarketdata-com/openapi/twmarketdata-com-fundamentals-api-openapi.yml
- filename: twmarketdata-com-market-prices-api-openapi.yml
  format: yaml
  label: twmarketdata-com Market Prices API
  slug: twmarketdata-com-market-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twmarketdata-com/openapi/twmarketdata-com-market-prices-api-openapi.yml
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
  domain: twmarketdata.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  8 12:21:43 2027 GMT
  host: twmarketdata.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Mar 12 11:59:46 2027 GMT
  host: api.twmarketdata.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: twmarketdata-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for twmarketdata-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: twmarketdata-com
provider_slug: twmarketdata-com
slug: twmarketdata-com-domain-security
source_filename: twmarketdata-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: twmarketdata.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 12:21:43 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.twmarketdata.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 11:59:46 2027 GMT\n  hsts: null\ndomains:\n- domain: twmarketdata.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/twmarketdata-com/security/twmarketdata-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Finance
- Market Data
- Taiwan
---
