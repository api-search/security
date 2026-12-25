---
api_specs:
- filename: golfdata-io-account-api-openapi.yml
  format: yaml
  label: golfdata.io Account API
  slug: golfdata-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/golfdata-io/openapi/golfdata-io-account-api-openapi.yml
- filename: golfdata-io-clubs-api-openapi.yml
  format: yaml
  label: golfdata.io Clubs API
  slug: golfdata-io-clubs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/golfdata-io/openapi/golfdata-io-clubs-api-openapi.yml
- filename: golfdata-io-courses-api-openapi.yml
  format: yaml
  label: golfdata.io Courses API
  slug: golfdata-io-courses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/golfdata-io/openapi/golfdata-io-courses-api-openapi.yml
- filename: golfdata-io-download-api-openapi.yml
  format: yaml
  label: golfdata.io Download API
  slug: golfdata-io-download-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/golfdata-io/openapi/golfdata-io-download-api-openapi.yml
- filename: golfdata-io-feedback-api-openapi.yml
  format: yaml
  label: golfdata.io Feedback API
  slug: golfdata-io-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/golfdata-io/openapi/golfdata-io-feedback-api-openapi.yml
- filename: golfdata-io-meta-api-openapi.yml
  format: yaml
  label: golfdata.io Meta API
  slug: golfdata-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/golfdata-io/openapi/golfdata-io-meta-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: golfdata.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Mar  5 15:59:44 2027 GMT
  host: golfdata.io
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: golfdata.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for golfdata.io, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: golfdata.io
provider_slug: golfdata-io
slug: golfdata-io-domain-security
source_filename: golfdata-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: golfdata.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 15:59:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: golfdata.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/golfdata-io/security/golfdata-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Golf
- Golf Courses
- Sports
- Scorecards
- Course Rating
- GPS
- Geolocation
- CSV
- MCP
---
