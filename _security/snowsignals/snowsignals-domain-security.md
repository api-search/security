---
api_specs:
- filename: snowsignals-notifications-api-openapi.yml
  format: yaml
  label: SnowSignals Notifications API
  slug: snowsignals-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snowsignals/openapi/snowsignals-notifications-api-openapi.yml
- filename: snowsignals-phase-api-openapi.yml
  format: yaml
  label: SnowSignals Phase API
  slug: snowsignals-phase-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snowsignals/openapi/snowsignals-phase-api-openapi.yml
- filename: snowsignals-phases-api-openapi.yml
  format: yaml
  label: SnowSignals Phases API
  slug: snowsignals-phases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snowsignals/openapi/snowsignals-phases-api-openapi.yml
- filename: snowsignals-time-api-openapi.yml
  format: yaml
  label: SnowSignals Time API
  slug: snowsignals-time-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snowsignals/openapi/snowsignals-time-api-openapi.yml
- filename: snowsignals-user-api-openapi.yml
  format: yaml
  label: SnowSignals User API
  slug: snowsignals-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snowsignals/openapi/snowsignals-user-api-openapi.yml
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
  domain: snowsignals.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  2 12:57:12 2027 GMT
  host: snowsignals.io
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
- host: pay.snowsignals.io
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: SnowSignals Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SnowSignals, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SnowSignals
provider_slug: snowsignals
slug: snowsignals-domain-security
source_filename: snowsignals-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: snowsignals.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 12:57:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: pay.snowsignals.io\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: snowsignals.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/snowsignals/security/snowsignals-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cryptocurrency
- Market Data
- Bitcoin
- Analytics
- Market Phase
- Regime
- trendvane
- DaaS
- MCP
- Agent-Native
- Financial Data
- x402
---
