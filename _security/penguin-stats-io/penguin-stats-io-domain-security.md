---
api_specs:
- filename: penguin-stats-io-account-api-openapi.yml
  format: yaml
  label: Penguin Statistics Account API
  slug: penguin-stats-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penguin-stats-io/openapi/penguin-stats-io-account-api-openapi.yml
- filename: penguin-stats-io-eventperiod-api-openapi.yml
  format: yaml
  label: Penguin Statistics Event Period API
  slug: penguin-stats-io-eventperiod-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penguin-stats-io/openapi/penguin-stats-io-eventperiod-api-openapi.yml
- filename: penguin-stats-io-formula-api-openapi.yml
  format: yaml
  label: Penguin Statistics Formula API
  slug: penguin-stats-io-formula-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penguin-stats-io/openapi/penguin-stats-io-formula-api-openapi.yml
- filename: penguin-stats-io-frontendconfig-api-openapi.yml
  format: yaml
  label: Penguin Statistics Frontend Config API
  slug: penguin-stats-io-frontendconfig-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penguin-stats-io/openapi/penguin-stats-io-frontendconfig-api-openapi.yml
- filename: penguin-stats-io-item-api-openapi.yml
  format: yaml
  label: Penguin Statistics Item API
  slug: penguin-stats-io-item-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penguin-stats-io/openapi/penguin-stats-io-item-api-openapi.yml
- filename: penguin-stats-io-notice-api-openapi.yml
  format: yaml
  label: Penguin Statistics Notice API
  slug: penguin-stats-io-notice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penguin-stats-io/openapi/penguin-stats-io-notice-api-openapi.yml
- filename: penguin-stats-io-report-api-openapi.yml
  format: yaml
  label: Penguin Statistics Report API
  slug: penguin-stats-io-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penguin-stats-io/openapi/penguin-stats-io-report-api-openapi.yml
- filename: penguin-stats-io-result-api-openapi.yml
  format: yaml
  label: Penguin Statistics Result API
  slug: penguin-stats-io-result-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penguin-stats-io/openapi/penguin-stats-io-result-api-openapi.yml
- filename: penguin-stats-io-sitestats-api-openapi.yml
  format: yaml
  label: Penguin Statistics Site Stats API
  slug: penguin-stats-io-sitestats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penguin-stats-io/openapi/penguin-stats-io-sitestats-api-openapi.yml
- filename: penguin-stats-io-stage-api-openapi.yml
  format: yaml
  label: Penguin Statistics Stage API
  slug: penguin-stats-io-stage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penguin-stats-io/openapi/penguin-stats-io-stage-api-openapi.yml
- filename: penguin-stats-io-zone-api-openapi.yml
  format: yaml
  label: Penguin Statistics Zone API
  slug: penguin-stats-io-zone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/penguin-stats-io/openapi/penguin-stats-io-zone-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: penguin-stats.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 18 19:40:36 2027 GMT
  host: penguin-stats.io
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Penguin Statistics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Penguin Statistics, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Penguin Statistics
provider_slug: penguin-stats-io
slug: penguin-stats-io-domain-security
source_filename: penguin-stats-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: penguin-stats.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 19:40:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: penguin-stats.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/penguin-stats-io/security/penguin-stats-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Gaming
- Statistics
- Open Data
- Crowdsourcing
- MCP
- Arknights
---
