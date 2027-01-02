---
api_specs:
- filename: goal-api-com-coaches-api-openapi.yml
  format: yaml
  label: GOAL API Coaches API
  slug: goal-api-com-coaches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goal-api-com/openapi/goal-api-com-coaches-api-openapi.yml
- filename: goal-api-com-countries-api-openapi.yml
  format: yaml
  label: GOAL API Countries API
  slug: goal-api-com-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goal-api-com/openapi/goal-api-com-countries-api-openapi.yml
- filename: goal-api-com-fixtures-api-openapi.yml
  format: yaml
  label: GOAL API Fixtures API
  slug: goal-api-com-fixtures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goal-api-com/openapi/goal-api-com-fixtures-api-openapi.yml
- filename: goal-api-com-head-to-head-api-openapi.yml
  format: yaml
  label: GOAL API Head to head API
  slug: goal-api-com-head-to-head-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goal-api-com/openapi/goal-api-com-head-to-head-api-openapi.yml
- filename: goal-api-com-leagues-api-openapi.yml
  format: yaml
  label: GOAL API Leagues API
  slug: goal-api-com-leagues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goal-api-com/openapi/goal-api-com-leagues-api-openapi.yml
- filename: goal-api-com-news-api-openapi.yml
  format: yaml
  label: GOAL API News API
  slug: goal-api-com-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goal-api-com/openapi/goal-api-com-news-api-openapi.yml
- filename: goal-api-com-odds-api-openapi.yml
  format: yaml
  label: GOAL API Odds API
  slug: goal-api-com-odds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goal-api-com/openapi/goal-api-com-odds-api-openapi.yml
- filename: goal-api-com-players-api-openapi.yml
  format: yaml
  label: GOAL API Players API
  slug: goal-api-com-players-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goal-api-com/openapi/goal-api-com-players-api-openapi.yml
- filename: goal-api-com-predictions-api-openapi.yml
  format: yaml
  label: GOAL API Predictions API
  slug: goal-api-com-predictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goal-api-com/openapi/goal-api-com-predictions-api-openapi.yml
- filename: goal-api-com-results-api-openapi.yml
  format: yaml
  label: GOAL API Results API
  slug: goal-api-com-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goal-api-com/openapi/goal-api-com-results-api-openapi.yml
- filename: goal-api-com-standings-api-openapi.yml
  format: yaml
  label: GOAL API Standings API
  slug: goal-api-com-standings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goal-api-com/openapi/goal-api-com-standings-api-openapi.yml
- filename: goal-api-com-teams-api-openapi.yml
  format: yaml
  label: GOAL API Teams API
  slug: goal-api-com-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goal-api-com/openapi/goal-api-com-teams-api-openapi.yml
- filename: goal-api-com-videos-api-openapi.yml
  format: yaml
  label: GOAL API Videos API
  slug: goal-api-com-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goal-api-com/openapi/goal-api-com-videos-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-21'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: goal-api.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 30 01:12:06 2027 GMT
  host: goal-api.com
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
name: GOAL API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GOAL API, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: GOAL API
provider_slug: goal-api-com
slug: goal-api-com-domain-security
source_filename: goal-api-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: goal-api.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 01:12:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: goal-api.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/goal-api-com/security/goal-api-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Sports
- Data
- Football
---
