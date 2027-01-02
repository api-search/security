---
api_specs:
- filename: tibber-devices-api-openapi.yml
  format: yaml
  label: Tibber Devices API
  slug: tibber-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tibber/openapi/tibber-devices-api-openapi.yml
- filename: tibber-history-api-openapi.yml
  format: yaml
  label: Tibber History API
  slug: tibber-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tibber/openapi/tibber-history-api-openapi.yml
- filename: tibber-homes-api-openapi.yml
  format: yaml
  label: Tibber Homes API
  slug: tibber-homes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tibber/openapi/tibber-homes-api-openapi.yml
- filename: tibber-graph-ql-api-openapi.yml
  format: yaml
  label: Tibber Graph QL API
  slug: tibber-graph-ql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tibber/openapi/tibber-graph-ql-api-openapi.yml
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
  domain: tibber.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - miro
  - slack
  - stripe
hosts:
- cert_expires: Feb  3 23:59:59 2027 GMT
  host: tibber.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 13 01:10:18 2027 GMT
  host: developer.tibber.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 13 01:10:18 2027 GMT
  host: api.tibber.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Tibber Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tibber, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Tibber
provider_slug: tibber
slug: tibber-domain-security
source_filename: tibber-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tibber.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.tibber.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 13 01:10:18 2027 GMT\n  hsts: null\n- host: api.tibber.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 13 01:10:18 2027 GMT\n  hsts: null\ndomains:\n- domain: tibber.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tibber/security/tibber-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Energy
- Smart Home
- Smart Meter
- Electricity Pricing
- EV Charging
- Heat Pump
- Solar Inverter
- Home Battery
- GraphQL
- OAuth
- Nordic
- Authentication
---
