---
api_specs:
- filename: nearmap-coverage-api-openapi.yml
  format: yaml
  label: Nearmap Coverage API
  slug: nearmap-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nearmap/openapi/nearmap-coverage-api-openapi.yml
- filename: nearmap-tiles-api-openapi.yml
  format: yaml
  label: Nearmap Tiles API
  slug: nearmap-tiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nearmap/openapi/nearmap-tiles-api-openapi.yml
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
  domain: nearmap.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - atlassian
  - dropbox
  - google
  - miro
hosts:
- cert_expires: Jan 11 05:53:17 2027 GMT
  host: www.nearmap.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 18:50:02 2027 GMT
  host: developer.nearmap.com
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
- cert_expires: Jun  7 06:37:46 2027 GMT
  host: api.nearmap.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Nearmap Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nearmap, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Nearmap
provider_slug: nearmap
slug: nearmap-domain-security
source_filename: nearmap-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nearmap.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 05:53:17 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.nearmap.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 18:50:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.nearmap.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  7 06:37:46 2027 GMT\n  hsts: null\ndomains:\n- domain: nearmap.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - atlassian\n  - dropbox\n  - google\n  - miro\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nearmap/security/nearmap-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Aerial Imagery
- Geospatial
- Property Intelligence
---
