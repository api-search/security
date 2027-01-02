---
api_specs:
- filename: thesports-competitions-api-openapi.yml
  format: yaml
  label: TheSports Competitions API
  slug: thesports-competitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thesports/openapi/thesports-competitions-api-openapi.yml
- filename: thesports-matches-api-openapi.yml
  format: yaml
  label: TheSports Matches API
  slug: thesports-matches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thesports/openapi/thesports-matches-api-openapi.yml
- filename: thesports-players-api-openapi.yml
  format: yaml
  label: TheSports Players API
  slug: thesports-players-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thesports/openapi/thesports-players-api-openapi.yml
- filename: thesports-standings-api-openapi.yml
  format: yaml
  label: TheSports Standings API
  slug: thesports-standings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thesports/openapi/thesports-standings-api-openapi.yml
- filename: thesports-statistics-api-openapi.yml
  format: yaml
  label: TheSports Statistics API
  slug: thesports-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thesports/openapi/thesports-statistics-api-openapi.yml
- filename: thesports-teams-api-openapi.yml
  format: yaml
  label: TheSports Teams API
  slug: thesports-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thesports/openapi/thesports-teams-api-openapi.yml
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
  domain: thesports.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  2 01:45:06 2027 GMT
  host: www.thesports.com
  hsts: false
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
- cert_expires: Feb 22 19:19:38 2027 GMT
  host: api.thesports.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: TheSports Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TheSports, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: TheSports
provider_slug: thesports
slug: thesports-domain-security
source_filename: thesports-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.thesports.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 01:45:06 2027 GMT\n  hsts: false\n- host: api.thesports.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 19:19:38 2027 GMT\n  hsts: false\ndomains:\n- domain: thesports.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thesports/security/thesports-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Sports
- Football
- Basketball
- Tennis
- Esports
- Data
- Real-Time
---
