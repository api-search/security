---
api_specs:
- filename: isports-api-basketball-common-api-api-openapi.yml
  format: yaml
  label: iSports API Basketball Common API
  slug: isports-api-basketball-common-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isports-api/openapi/isports-api-basketball-common-api-api-openapi.yml
- filename: isports-api-basketball-live-animation-api-openapi.yml
  format: yaml
  label: iSports API Basketball Live animation API
  slug: isports-api-basketball-live-animation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isports-api/openapi/isports-api-basketball-live-animation-api-openapi.yml
- filename: isports-api-basketball-live-data-api-openapi.yml
  format: yaml
  label: iSports API Basketball Live Data API
  slug: isports-api-basketball-live-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isports-api/openapi/isports-api-basketball-live-data-api-openapi.yml
- filename: isports-api-basketball-odds-api-openapi.yml
  format: yaml
  label: iSports API Basketball Odds API
  slug: isports-api-basketball-odds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isports-api/openapi/isports-api-basketball-odds-api-openapi.yml
- filename: isports-api-basketball-profile-api-openapi.yml
  format: yaml
  label: iSports API Basketball Profile API
  slug: isports-api-basketball-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isports-api/openapi/isports-api-basketball-profile-api-openapi.yml
- filename: isports-api-basketball-stats-api-openapi.yml
  format: yaml
  label: iSports API Basketball Stats API
  slug: isports-api-basketball-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isports-api/openapi/isports-api-basketball-stats-api-openapi.yml
- filename: isports-api-football-common-api-api-openapi.yml
  format: yaml
  label: iSports API Football Common API
  slug: isports-api-football-common-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isports-api/openapi/isports-api-football-common-api-api-openapi.yml
- filename: isports-api-football-european-odds-200-agencies-api-openapi.yml
  format: yaml
  label: iSports API Football European Odds (200+ Agencies) API
  slug: isports-api-football-european-odds-200-agencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isports-api/openapi/isports-api-football-european-odds-200-agencies-api-openapi.yml
- filename: isports-api-football-live-animation-api-openapi.yml
  format: yaml
  label: iSports API Football Live animation API
  slug: isports-api-football-live-animation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isports-api/openapi/isports-api-football-live-animation-api-openapi.yml
- filename: isports-api-football-live-data-api-openapi.yml
  format: yaml
  label: iSports API Football Live Data API
  slug: isports-api-football-live-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isports-api/openapi/isports-api-football-live-data-api-openapi.yml
- filename: isports-api-football-multiple-languages-api-openapi.yml
  format: yaml
  label: iSports API Football Multiple languages API
  slug: isports-api-football-multiple-languages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isports-api/openapi/isports-api-football-multiple-languages-api-openapi.yml
- filename: isports-api-football-odds-18-agencies-api-openapi.yml
  format: yaml
  label: iSports API Football Odds (18 Agencies) API
  slug: isports-api-football-odds-18-agencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isports-api/openapi/isports-api-football-odds-18-agencies-api-openapi.yml
- filename: isports-api-football-other-odds-api-openapi.yml
  format: yaml
  label: iSports API Football Other Odds API
  slug: isports-api-football-other-odds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isports-api/openapi/isports-api-football-other-odds-api-openapi.yml
- filename: isports-api-football-profile-api-openapi.yml
  format: yaml
  label: iSports API Football Profile API
  slug: isports-api-football-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isports-api/openapi/isports-api-football-profile-api-openapi.yml
- filename: isports-api-football-stats-api-openapi.yml
  format: yaml
  label: iSports API Football Stats API
  slug: isports-api-football-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isports-api/openapi/isports-api-football-stats-api-openapi.yml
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
  domain: isportsapi.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 23:59:59 2027 GMT
  host: www.isportsapi.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 23:59:59 2027 GMT
  host: api.isportsapi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb 14 23:59:59 2027 GMT
  host: api2.isportsapi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: iSports API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for iSports API, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: iSports API
provider_slug: isports-api
slug: isports-api-domain-security
source_filename: isports-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.isportsapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 23:59:59 2027 GMT\n  hsts: false\n- host: api.isportsapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 14 23:59:59 2027 GMT\n  hsts: null\n- host: api2.isportsapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 14 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: isportsapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/isports-api/security/isports-api-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Sports API
- Sports Data
- Football
- Basketball
- Odds
- Live Data
- Sports Statistics
- Live Scores
- Widgets
- REST API
---
