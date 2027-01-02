---
api_specs:
- filename: swish-analytics-atp-tennis-api-openapi.yml
  format: yaml
  label: Swish Analytics ATP Tennis API
  slug: swish-analytics-atp-tennis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swish-analytics/openapi/swish-analytics-atp-tennis-api-openapi.yml
- filename: swish-analytics-bet-request-api-openapi.yml
  format: yaml
  label: Swish Analytics Bet Request API
  slug: swish-analytics-bet-request-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swish-analytics/openapi/swish-analytics-bet-request-api-openapi.yml
- filename: swish-analytics-mlb-api-openapi.yml
  format: yaml
  label: Swish Analytics MLB API
  slug: swish-analytics-mlb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swish-analytics/openapi/swish-analytics-mlb-api-openapi.yml
- filename: swish-analytics-nba-api-openapi.yml
  format: yaml
  label: Swish Analytics NBA API
  slug: swish-analytics-nba-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swish-analytics/openapi/swish-analytics-nba-api-openapi.yml
- filename: swish-analytics-ncaa-basketball-api-openapi.yml
  format: yaml
  label: Swish Analytics NCAA Basketball API
  slug: swish-analytics-ncaa-basketball-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swish-analytics/openapi/swish-analytics-ncaa-basketball-api-openapi.yml
- filename: swish-analytics-ncaa-football-api-openapi.yml
  format: yaml
  label: Swish Analytics NCAA Football API
  slug: swish-analytics-ncaa-football-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swish-analytics/openapi/swish-analytics-ncaa-football-api-openapi.yml
- filename: swish-analytics-nfl-api-openapi.yml
  format: yaml
  label: Swish Analytics NFL API
  slug: swish-analytics-nfl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swish-analytics/openapi/swish-analytics-nfl-api-openapi.yml
- filename: swish-analytics-nhl-api-openapi.yml
  format: yaml
  label: Swish Analytics NHL API
  slug: swish-analytics-nhl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swish-analytics/openapi/swish-analytics-nhl-api-openapi.yml
- filename: swish-analytics-soccer-api-openapi.yml
  format: yaml
  label: Swish Analytics Soccer API
  slug: swish-analytics-soccer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swish-analytics/openapi/swish-analytics-soccer-api-openapi.yml
- filename: swish-analytics-wta-tennis-api-openapi.yml
  format: yaml
  label: Swish Analytics WTA Tennis API
  slug: swish-analytics-wta-tennis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swish-analytics/openapi/swish-analytics-wta-tennis-api-openapi.yml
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
  domain: swishanalytics.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
hosts:
- cert_expires: Feb 12 04:36:48 2027 GMT
  host: swishanalytics.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  5 06:06:53 2027 GMT
  host: docs.swishanalytics.com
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
- cert_expires: Jun  1 11:53:02 2027 GMT
  host: api.swishanalytics.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Swish Analytics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Swish Analytics, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Swish Analytics
provider_slug: swish-analytics
slug: swish-analytics-domain-security
source_filename: swish-analytics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: swishanalytics.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 04:36:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.swishanalytics.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 06:06:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.swishanalytics.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  1 11:53:02 2027 GMT\n  hsts: null\ndomains:\n- domain: swishanalytics.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/swish-analytics/security/swish-analytics-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Sports
- Sports Betting
- Sportsbook
- Analytics
- Machine Learning
- Odds
- Player Props
- Data
- Predictions
---
