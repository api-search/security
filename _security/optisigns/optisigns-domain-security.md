---
api_specs:
- filename: optisigns.opencollection.json
  format: json
  label: OptiSigns Devices API
  slug: optisigns-devices-api
  spec_type: Postman
  url: https://artifacts.apis.io/optisigns/collections/optisigns.opencollection.json
- filename: optisigns.opencollection.json
  format: json
  label: OptiSigns Assets API
  slug: optisigns-assets-api
  spec_type: Postman
  url: https://artifacts.apis.io/optisigns/collections/optisigns.opencollection.json
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: optisigns.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - openai
  - stripe
  - zoom
hosts:
- cert_expires: Jan 27 16:00:09 2027 GMT
  host: www.optisigns.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  1 13:49:43 2027 GMT
  host: docs.optisigns.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr  2 23:59:59 2027 GMT
  host: graphql-gateway.optisigns.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: OptiSigns Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OptiSigns, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: OptiSigns
provider_slug: optisigns
slug: optisigns-domain-security
source_filename: optisigns-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.optisigns.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 16:00:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.optisigns.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 13:49:43 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: graphql-gateway.optisigns.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  2 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: optisigns.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - openai\n  - stripe\n  - zoom\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/optisigns/security/optisigns-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Digital Signage
- Screens
- Content Management
- GraphQL
- Displays
- Playlists
---
