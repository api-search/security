---
api_specs:
- filename: apexvol-com-account-and-index-api-openapi.yml
  format: yaml
  label: ApexVol Account and index API
  slug: apexvol-com-account-and-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apexvol-com/openapi/apexvol-com-account-and-index-api-openapi.yml
- filename: apexvol-com-earnings-and-expected-move-api-openapi.yml
  format: yaml
  label: ApexVol Earnings and expected move API
  slug: apexvol-com-earnings-and-expected-move-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apexvol-com/openapi/apexvol-com-earnings-and-expected-move-api-openapi.yml
- filename: apexvol-com-events-and-calendars-api-openapi.yml
  format: yaml
  label: ApexVol Events and calendars API
  slug: apexvol-com-events-and-calendars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apexvol-com/openapi/apexvol-com-events-and-calendars-api-openapi.yml
- filename: apexvol-com-gamma-exposure-api-openapi.yml
  format: yaml
  label: ApexVol Gamma exposure API
  slug: apexvol-com-gamma-exposure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apexvol-com/openapi/apexvol-com-gamma-exposure-api-openapi.yml
- filename: apexvol-com-implied-volatility-api-openapi.yml
  format: yaml
  label: ApexVol Implied volatility API
  slug: apexvol-com-implied-volatility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apexvol-com/openapi/apexvol-com-implied-volatility-api-openapi.yml
- filename: apexvol-com-options-chain-api-openapi.yml
  format: yaml
  label: ApexVol Options chain API
  slug: apexvol-com-options-chain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apexvol-com/openapi/apexvol-com-options-chain-api-openapi.yml
- filename: apexvol-com-options-flow-api-openapi.yml
  format: yaml
  label: ApexVol Options flow API
  slug: apexvol-com-options-flow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apexvol-com/openapi/apexvol-com-options-flow-api-openapi.yml
- filename: apexvol-com-options-greeks-api-openapi.yml
  format: yaml
  label: ApexVol Options Greeks API
  slug: apexvol-com-options-greeks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apexvol-com/openapi/apexvol-com-options-greeks-api-openapi.yml
- filename: apexvol-com-portfolio-risk-api-openapi.yml
  format: yaml
  label: ApexVol Portfolio risk API
  slug: apexvol-com-portfolio-risk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apexvol-com/openapi/apexvol-com-portfolio-risk-api-openapi.yml
- filename: apexvol-com-screeners-api-openapi.yml
  format: yaml
  label: ApexVol Screeners API
  slug: apexvol-com-screeners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apexvol-com/openapi/apexvol-com-screeners-api-openapi.yml
- filename: apexvol-com-stock-analytics-api-openapi.yml
  format: yaml
  label: ApexVol Stock analytics API
  slug: apexvol-com-stock-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apexvol-com/openapi/apexvol-com-stock-analytics-api-openapi.yml
- filename: apexvol-com-strategies-api-openapi.yml
  format: yaml
  label: ApexVol Strategies API
  slug: apexvol-com-strategies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apexvol-com/openapi/apexvol-com-strategies-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: apexvol.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 19:09:50 2027 GMT
  host: apexvol.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ApexVol Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ApexVol, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ApexVol
provider_slug: apexvol-com
slug: apexvol-com-domain-security
source_filename: apexvol-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: apexvol.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 19:09:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: apexvol.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apexvol-com/security/apexvol-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Options
- Analytics
- Trading
- Finance
- Terminal
---
