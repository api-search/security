---
api_specs:
- filename: roomkeypms-pos-api-openapi.yml
  format: yaml
  label: RoomKeyPMS POS API
  slug: roomkeypms-pos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roomkeypms/openapi/roomkeypms-pos-api-openapi.yml
- filename: roomkeypms-reservation-data-api-openapi.yml
  format: yaml
  label: RoomKeyPMS Reservation Data API
  slug: roomkeypms-reservation-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roomkeypms/openapi/roomkeypms-reservation-data-api-openapi.yml
- filename: roomkeypms-statistics-api-openapi.yml
  format: yaml
  label: RoomKeyPMS Statistics API
  slug: roomkeypms-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roomkeypms/openapi/roomkeypms-statistics-api-openapi.yml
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
  domain: roomkeypms.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - facebook
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: welcometorsi.net
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 23 20:51:41 2027 GMT
  host: roomkeypms.com
  hsts: false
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
- cert_expires: Mar  5 21:44:48 2027 GMT
  host: support.roomkeypms.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb 11 11:33:28 2027 GMT
  host: www.welcometorsi.net
  hsts: true
  hsts_max_age: 15552000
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: RoomKeyPMS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RoomKeyPMS, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: RoomKeyPMS
provider_slug: roomkeypms
slug: roomkeypms-domain-security
source_filename: roomkeypms-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: roomkeypms.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 20:51:41 2027 GMT\n  hsts: false\n- host: support.roomkeypms.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 21:44:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.welcometorsi.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 11:33:28 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: roomkeypms.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all:\
  \ ~all\n  txt_verifications:\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: welcometorsi.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/roomkeypms/security/roomkeypms-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Hospitality
- Hotel Technology
- Property Management System
- PMS
- Reservations
- Point-of-Sale
- Gated API
---
