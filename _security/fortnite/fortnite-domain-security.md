---
api_specs:
- filename: fortnite-challenges-api-openapi.yml
  format: yaml
  label: Fortnite Tracker Challenges API
  slug: fortnite-challenges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fortnite/openapi/fortnite-challenges-api-openapi.yml
- filename: fortnite-leaderboards-api-openapi.yml
  format: yaml
  label: Fortnite Tracker Leaderboards API
  slug: fortnite-leaderboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fortnite/openapi/fortnite-leaderboards-api-openapi.yml
- filename: fortnite-power-rankings-api-openapi.yml
  format: yaml
  label: Fortnite Tracker Power Rankings API
  slug: fortnite-power-rankings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fortnite/openapi/fortnite-power-rankings-api-openapi.yml
- filename: fortnite-profile-api-openapi.yml
  format: yaml
  label: Fortnite Tracker Profile API
  slug: fortnite-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fortnite/openapi/fortnite-profile-api-openapi.yml
- filename: fortnite-store-api-openapi.yml
  format: yaml
  label: Fortnite Tracker Store API
  slug: fortnite-store-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fortnite/openapi/fortnite-store-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fortnitetracker.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 14 11:35:03 2027 GMT
  host: fortnitetracker.com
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
- host: api.fortnitetracker.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Fortnite Tracker Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fortnite Tracker, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Fortnite Tracker
provider_slug: fortnite
slug: fortnite-domain-security
source_filename: fortnite-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fortnitetracker.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 11:35:03 2027 GMT\n  hsts: null\n- host: api.fortnitetracker.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: fortnitetracker.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fortnite/security/fortnite-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Public APIs
- Fortnite
- Player Statistics
- Esports
- Tracker Network
- Gaming
- Video Games
---
