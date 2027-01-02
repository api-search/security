---
api_specs:
- filename: sidequest-apps-api-openapi.yml
  format: yaml
  label: SideQuest Apps API
  slug: sidequest-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sidequest/openapi/sidequest-apps-api-openapi.yml
- filename: sidequest-developers-api-openapi.yml
  format: yaml
  label: SideQuest Developers API
  slug: sidequest-developers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sidequest/openapi/sidequest-developers-api-openapi.yml
- filename: sidequest-users-api-openapi.yml
  format: yaml
  label: SideQuest Users API
  slug: sidequest-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sidequest/openapi/sidequest-users-api-openapi.yml
- filename: sidequest-usersapps-api-openapi.yml
  format: yaml
  label: SideQuest UsersApps API
  slug: sidequest-usersapps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sidequest/openapi/sidequest-usersapps-api-openapi.yml
- filename: sidequest-oauth2-api-openapi.yml
  format: yaml
  label: SideQuest O Auth2 API
  slug: sidequest-oauth2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sidequest/openapi/sidequest-oauth2-api-openapi.yml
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
  domain: sidequestvr.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  4 15:29:52 2027 GMT
  host: www.sidequestvr.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  4 15:29:52 2027 GMT
  host: api.sidequestvr.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: SideQuest Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SideQuest, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SideQuest
provider_slug: sidequest
slug: sidequest-domain-security
source_filename: sidequest-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sidequestvr.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 15:29:52 2027 GMT\n  hsts: false\n- host: api.sidequestvr.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 15:29:52 2027 GMT\n  hsts: null\ndomains:\n- domain: sidequestvr.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sidequest/security/sidequest-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Consumer
- Virtual Reality
- Extended Reality
- Gaming
- App Store
- Developers
---
