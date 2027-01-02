---
api_specs:
- filename: oddsjam-fixtures-api-openapi.yml
  format: yaml
  label: OddsJam Fixtures API
  slug: oddsjam-fixtures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddsjam/openapi/oddsjam-fixtures-api-openapi.yml
- filename: oddsjam-futures-api-openapi.yml
  format: yaml
  label: OddsJam Futures API
  slug: oddsjam-futures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddsjam/openapi/oddsjam-futures-api-openapi.yml
- filename: oddsjam-grader-api-openapi.yml
  format: yaml
  label: OddsJam Grader API
  slug: oddsjam-grader-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddsjam/openapi/oddsjam-grader-api-openapi.yml
- filename: oddsjam-injuries-api-openapi.yml
  format: yaml
  label: OddsJam Injuries API
  slug: oddsjam-injuries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddsjam/openapi/oddsjam-injuries-api-openapi.yml
- filename: oddsjam-leagues-api-openapi.yml
  format: yaml
  label: OddsJam Leagues API
  slug: oddsjam-leagues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddsjam/openapi/oddsjam-leagues-api-openapi.yml
- filename: oddsjam-markets-api-openapi.yml
  format: yaml
  label: OddsJam Markets API
  slug: oddsjam-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddsjam/openapi/oddsjam-markets-api-openapi.yml
- filename: oddsjam-players-api-openapi.yml
  format: yaml
  label: OddsJam Players API
  slug: oddsjam-players-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddsjam/openapi/oddsjam-players-api-openapi.yml
- filename: oddsjam-sports-api-openapi.yml
  format: yaml
  label: OddsJam Sports API
  slug: oddsjam-sports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddsjam/openapi/oddsjam-sports-api-openapi.yml
- filename: oddsjam-sportsbooks-api-openapi.yml
  format: yaml
  label: OddsJam Sportsbooks API
  slug: oddsjam-sportsbooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddsjam/openapi/oddsjam-sportsbooks-api-openapi.yml
- filename: oddsjam-streaming-api-openapi.yml
  format: yaml
  label: OddsJam Streaming API
  slug: oddsjam-streaming-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddsjam/openapi/oddsjam-streaming-api-openapi.yml
- filename: oddsjam-teams-api-openapi.yml
  format: yaml
  label: OddsJam Teams API
  slug: oddsjam-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddsjam/openapi/oddsjam-teams-api-openapi.yml
- filename: oddsjam-tournaments-api-openapi.yml
  format: yaml
  label: OddsJam Tournaments API
  slug: oddsjam-tournaments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddsjam/openapi/oddsjam-tournaments-api-openapi.yml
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
  domain: oddsjam.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - facebook
  - google
  - stripe
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: opticodds.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 13:00:23 2027 GMT
  host: oddsjam.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 12 12:46:58 2027 GMT
  host: api.opticodds.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: OddsJam Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OddsJam, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: OddsJam
provider_slug: oddsjam
slug: oddsjam-domain-security
source_filename: oddsjam-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: oddsjam.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 13:00:23 2027 GMT\n  hsts: null\n- host: api.opticodds.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 12:46:58 2027 GMT\n  hsts: null\ndomains:\n- domain: oddsjam.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - facebook\n  - google\n  - stripe\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: opticodds.com\n  dnssec: false\n  dnssec_validated:\
  \ false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/oddsjam/security/oddsjam-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Odds
- Sports Betting
- Sportsbook
- Real-Time
- Sports
---
