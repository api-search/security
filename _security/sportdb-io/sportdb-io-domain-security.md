---
api_specs:
- filename: sportdb-io-ai-agents-api-openapi.yml
  format: yaml
  label: sportdb.io AI agents API
  slug: sportdb-io-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportdb-io/openapi/sportdb-io-ai-agents-api-openapi.yml
- filename: sportdb-io-analytics-api-openapi.yml
  format: yaml
  label: sportdb.io Analytics API
  slug: sportdb-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportdb-io/openapi/sportdb-io-analytics-api-openapi.yml
- filename: sportdb-io-data-api-openapi.yml
  format: yaml
  label: sportdb.io Data API
  slug: sportdb-io-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportdb-io/openapi/sportdb-io-data-api-openapi.yml
- filename: sportdb-io-hierarchy-api-openapi.yml
  format: yaml
  label: sportdb.io Hierarchy API
  slug: sportdb-io-hierarchy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportdb-io/openapi/sportdb-io-hierarchy-api-openapi.yml
- filename: sportdb-io-matches-api-openapi.yml
  format: yaml
  label: sportdb.io Matches API
  slug: sportdb-io-matches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportdb-io/openapi/sportdb-io-matches-api-openapi.yml
- filename: sportdb-io-meta-api-openapi.yml
  format: yaml
  label: sportdb.io Meta API
  slug: sportdb-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportdb-io/openapi/sportdb-io-meta-api-openapi.yml
- filename: sportdb-io-odds-api-openapi.yml
  format: yaml
  label: sportdb.io Odds API
  slug: sportdb-io-odds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportdb-io/openapi/sportdb-io-odds-api-openapi.yml
- filename: sportdb-io-players-clubs-api-openapi.yml
  format: yaml
  label: sportdb.io Players & clubs API
  slug: sportdb-io-players-clubs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportdb-io/openapi/sportdb-io-players-clubs-api-openapi.yml
- filename: sportdb-io-signals-api-openapi.yml
  format: yaml
  label: sportdb.io Signals API
  slug: sportdb-io-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sportdb-io/openapi/sportdb-io-signals-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-31'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sportdb.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 09:51:42 2027 GMT
  host: sportdb.io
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
name: sportdb.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for sportdb.io, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: sportdb.io
provider_slug: sportdb-io
slug: sportdb-io-domain-security
source_filename: sportdb-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-31'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sportdb.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 09:51:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sportdb.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-31'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sportdb-io/security/sportdb-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Sports
- Data
- API
- Odds
---
