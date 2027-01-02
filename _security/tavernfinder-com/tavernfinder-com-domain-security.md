---
api_specs:
- filename: tavernfinder-com-activities-api-openapi.yml
  format: yaml
  label: Tavern Finder Activities API
  slug: tavernfinder-com-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavernfinder-com/openapi/tavernfinder-com-activities-api-openapi.yml
- filename: tavernfinder-com-auth-api-openapi.yml
  format: yaml
  label: Tavern Finder Auth API
  slug: tavernfinder-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavernfinder-com/openapi/tavernfinder-com-auth-api-openapi.yml
- filename: tavernfinder-com-games-bgg-api-openapi.yml
  format: yaml
  label: Tavern Finder Games Bgg API
  slug: tavernfinder-com-games-bgg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavernfinder-com/openapi/tavernfinder-com-games-bgg-api-openapi.yml
- filename: tavernfinder-com-geo-api-openapi.yml
  format: yaml
  label: Tavern Finder Geo API
  slug: tavernfinder-com-geo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavernfinder-com/openapi/tavernfinder-com-geo-api-openapi.yml
- filename: tavernfinder-com-users-api-openapi.yml
  format: yaml
  label: Tavern Finder Users API
  slug: tavernfinder-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavernfinder-com/openapi/tavernfinder-com-users-api-openapi.yml
- filename: tavernfinder-com-venues-api-openapi.yml
  format: yaml
  label: Tavern Finder Venues API
  slug: tavernfinder-com-venues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tavernfinder-com/openapi/tavernfinder-com-venues-api-openapi.yml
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
  domain: tavernfinder.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 18:19:35 2027 GMT
  host: tavernfinder.com
  hsts: true
  hsts_max_age: 63072000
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
name: Tavern Finder Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tavern Finder, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Tavern Finder
provider_slug: tavernfinder-com
slug: tavernfinder-com-domain-security
source_filename: tavernfinder-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tavernfinder.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 18:19:35 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: tavernfinder.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tavernfinder-com/security/tavernfinder-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Gaming Events
- Tabletop Games
- Local Community
- Card Games
---
