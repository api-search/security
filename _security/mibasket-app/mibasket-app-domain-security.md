---
api_specs:
- filename: mibasket-app-estad-sticas-de-partidos-api-openapi.yml
  format: yaml
  label: Mi Basket Estadísticas de partidos API
  slug: mibasket-app-estad-sticas-de-partidos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mibasket-app/openapi/mibasket-app-estad-sticas-de-partidos-api-openapi.yml
- filename: mibasket-app-partidos-api-openapi.yml
  format: yaml
  label: Mi Basket Partidos API
  slug: mibasket-app-partidos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mibasket-app/openapi/mibasket-app-partidos-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: mibasket.app
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 19:49:12 2027 GMT
  host: mibasket.app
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
- cert_expires: Feb  8 23:23:25 2027 GMT
  host: developers.mibasket.app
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
- cert_expires: Feb 24 14:31:46 2027 GMT
  host: broadcast.mibasket.app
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Mi Basket Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mi Basket, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Mi Basket
provider_slug: mibasket-app
slug: mibasket-app-domain-security
source_filename: mibasket-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mibasket.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 19:49:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.mibasket.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 23:23:25 2027 GMT\n  hsts: false\n- host: broadcast.mibasket.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 14:31:46 2027 GMT\n  hsts: false\ndomains:\n- domain: mibasket.app\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n\
  \  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mibasket-app/security/mibasket-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Sports
- Basketball
- Uruguay
- Live Data
- Non-Profit
---
