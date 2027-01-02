---
api_specs:
- filename: ukg-ready-authentication-api-openapi.yml
  format: yaml
  label: UKG Ready Authentication API
  slug: ukg-ready-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ukg-ready/openapi/ukg-ready-authentication-api-openapi.yml
- filename: ukg-ready-content-api-openapi.yml
  format: yaml
  label: UKG Ready Content API
  slug: ukg-ready-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ukg-ready/openapi/ukg-ready-content-api-openapi.yml
- filename: ukg-ready-groups-api-openapi.yml
  format: yaml
  label: UKG Ready Groups API
  slug: ukg-ready-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ukg-ready/openapi/ukg-ready-groups-api-openapi.yml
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
  domain: ukg.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - facebook
  - google
  - microsoft
  - miro
  - openai
  - postman
  - slack
hosts:
- cert_expires: Feb  6 03:08:50 2027 GMT
  host: www.ukg.com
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
- cert_expires: Jan 29 11:40:24 2027 GMT
  host: developer.ukg.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: UKG Ready Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for UKG Ready, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: UKG Ready
provider_slug: ukg-ready
slug: ukg-ready-domain-security
source_filename: ukg-ready-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ukg.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 03:08:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.ukg.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 11:40:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ukg.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - openai\n  - postman\n  - slack\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ukg-ready/security/ukg-ready-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- HCM
- Payroll
- Workforce Management
- Time and Attendance
- Human Resources
- Benefits
- Employee Benefits
---
