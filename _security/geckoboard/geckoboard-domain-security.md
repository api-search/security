---
api_specs:
- filename: geckoboard-datasets-api-openapi.yml
  format: yaml
  label: Geckoboard Datasets API
  slug: geckoboard-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geckoboard/openapi/geckoboard-datasets-api-openapi.yml
- filename: geckoboard-health-api-openapi.yml
  format: yaml
  label: Geckoboard Health API
  slug: geckoboard-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geckoboard/openapi/geckoboard-health-api-openapi.yml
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
  domain: geckoboard.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - facebook
  - google
  - hubspot
  - microsoft
hosts:
- cert_expires: Jun 26 04:11:55 2027 GMT
  host: www.geckoboard.com
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 26 04:11:55 2027 GMT
  host: developer.geckoboard.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jun 26 04:11:55 2027 GMT
  host: api.geckoboard.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Geckoboard Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Geckoboard, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Geckoboard
provider_slug: geckoboard
slug: geckoboard-domain-security
source_filename: geckoboard-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.geckoboard.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 26 04:11:55 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\n- host: developer.geckoboard.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 26 04:11:55 2027 GMT\n  hsts: false\n- host: api.geckoboard.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 26 04:11:55 2027 GMT\n  hsts: null\ndomains:\n- domain: geckoboard.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - facebook\n  - google\n  - hubspot\n  - microsoft\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/geckoboard/security/geckoboard-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Dashboards
- Data Visualization
- Business Intelligence
- KPI Tracking
- Real-Time Reporting
- TV Dashboards
---
