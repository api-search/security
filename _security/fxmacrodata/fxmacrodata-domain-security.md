---
api_specs:
- filename: fxmacrodata-announcements-api-openapi.yml
  format: yaml
  label: FXMacroData Announcements API
  slug: fxmacrodata-announcements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fxmacrodata/openapi/fxmacrodata-announcements-api-openapi.yml
- filename: fxmacrodata-calendar-api-openapi.yml
  format: yaml
  label: FXMacroData Calendar API
  slug: fxmacrodata-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fxmacrodata/openapi/fxmacrodata-calendar-api-openapi.yml
- filename: fxmacrodata-commodities-api-openapi.yml
  format: yaml
  label: FXMacroData Commodities API
  slug: fxmacrodata-commodities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fxmacrodata/openapi/fxmacrodata-commodities-api-openapi.yml
- filename: fxmacrodata-data-catalogue-api-openapi.yml
  format: yaml
  label: FXMacroData Data Catalogue API
  slug: fxmacrodata-data-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fxmacrodata/openapi/fxmacrodata-data-catalogue-api-openapi.yml
- filename: fxmacrodata-factors-api-openapi.yml
  format: yaml
  label: FXMacroData Factors API
  slug: fxmacrodata-factors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fxmacrodata/openapi/fxmacrodata-factors-api-openapi.yml
- filename: fxmacrodata-fx-markets-api-openapi.yml
  format: yaml
  label: FXMacroData Fx Markets API
  slug: fxmacrodata-fx-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fxmacrodata/openapi/fxmacrodata-fx-markets-api-openapi.yml
- filename: fxmacrodata-health-api-openapi.yml
  format: yaml
  label: FXMacroData Health API
  slug: fxmacrodata-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fxmacrodata/openapi/fxmacrodata-health-api-openapi.yml
- filename: fxmacrodata-monetary-policy-api-openapi.yml
  format: yaml
  label: FXMacroData Monetary Policy API
  slug: fxmacrodata-monetary-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fxmacrodata/openapi/fxmacrodata-monetary-policy-api-openapi.yml
- filename: fxmacrodata-predictions-api-openapi.yml
  format: yaml
  label: FXMacroData Predictions API
  slug: fxmacrodata-predictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fxmacrodata/openapi/fxmacrodata-predictions-api-openapi.yml
- filename: fxmacrodata-press-releases-api-openapi.yml
  format: yaml
  label: FXMacroData Press Releases API
  slug: fxmacrodata-press-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fxmacrodata/openapi/fxmacrodata-press-releases-api-openapi.yml
- filename: fxmacrodata-settlement-api-openapi.yml
  format: yaml
  label: FXMacroData Settlement API
  slug: fxmacrodata-settlement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fxmacrodata/openapi/fxmacrodata-settlement-api-openapi.yml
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
  domain: fxmacrodata.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Feb 18 22:22:32 2027 GMT
  host: fxmacrodata.com
  hsts: null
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
- cert_expires: Feb 18 22:22:32 2027 GMT
  host: api.fxmacrodata.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: FXMacroData Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FXMacroData, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: FXMacroData
provider_slug: fxmacrodata
slug: fxmacrodata-domain-security
source_filename: fxmacrodata-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fxmacrodata.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 22:22:32 2027 GMT\n  hsts: null\n- host: api.fxmacrodata.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 22:22:32 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: fxmacrodata.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fxmacrodata/security/fxmacrodata-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Finance
- Data
- Foreign Exchange
---
