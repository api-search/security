---
api_specs:
- filename: pulsoid-features-api-openapi.yml
  format: yaml
  label: Pulsoid Features API
  slug: pulsoid-features-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulsoid/openapi/pulsoid-features-api-openapi.yml
- filename: pulsoid-geometry-dash-api-openapi.yml
  format: yaml
  label: Pulsoid Geometry Dash API
  slug: pulsoid-geometry-dash-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulsoid/openapi/pulsoid-geometry-dash-api-openapi.yml
- filename: pulsoid-heart-rate-api-openapi.yml
  format: yaml
  label: Pulsoid Heart Rate API
  slug: pulsoid-heart-rate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulsoid/openapi/pulsoid-heart-rate-api-openapi.yml
- filename: pulsoid-profile-api-openapi.yml
  format: yaml
  label: Pulsoid Profile API
  slug: pulsoid-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulsoid/openapi/pulsoid-profile-api-openapi.yml
- filename: pulsoid-statistics-api-openapi.yml
  format: yaml
  label: Pulsoid Statistics API
  slug: pulsoid-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulsoid/openapi/pulsoid-statistics-api-openapi.yml
- filename: pulsoid-token-api-openapi.yml
  format: yaml
  label: Pulsoid Token API
  slug: pulsoid-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulsoid/openapi/pulsoid-token-api-openapi.yml
- filename: pulsoid-widgets-api-openapi.yml
  format: yaml
  label: Pulsoid Widgets API
  slug: pulsoid-widgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulsoid/openapi/pulsoid-widgets-api-openapi.yml
- filename: pulsoid-oauth2-api-openapi.yml
  format: yaml
  label: Pulsoid O Auth2 API
  slug: pulsoid-oauth2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pulsoid/openapi/pulsoid-oauth2-api-openapi.yml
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
  domain: pulsoid.net
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 14 10:48:48 2027 GMT
  host: pulsoid.net
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 00:38:44 2027 GMT
  host: docs.pulsoid.net
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Mar 12 20:08:48 2027 GMT
  host: dev.pulsoid.net
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Pulsoid Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pulsoid, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Pulsoid
provider_slug: pulsoid
slug: pulsoid-domain-security
source_filename: pulsoid-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pulsoid.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 10:48:48 2027 GMT\n  hsts: false\n- host: docs.pulsoid.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 00:38:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: dev.pulsoid.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 20:08:48 2027 GMT\n  hsts: false\ndomains:\n- domain: pulsoid.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/pulsoid/security/pulsoid-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Heart Rate
- Health
- Wearables
- Real-Time
- Streaming
- WebSocket
- OAuth
- Authentication
---
