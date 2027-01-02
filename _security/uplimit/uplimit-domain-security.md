---
api_specs:
- filename: uplimit-course-api-openapi.yml
  format: yaml
  label: Uplimit Course API
  slug: uplimit-course-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uplimit/openapi/uplimit-course-api-openapi.yml
- filename: uplimit-export-api-openapi.yml
  format: yaml
  label: Uplimit Export API
  slug: uplimit-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uplimit/openapi/uplimit-export-api-openapi.yml
- filename: uplimit-platform-api-openapi.yml
  format: yaml
  label: Uplimit Platform API
  slug: uplimit-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uplimit/openapi/uplimit-platform-api-openapi.yml
- filename: uplimit-session-api-openapi.yml
  format: yaml
  label: Uplimit Session API
  slug: uplimit-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uplimit/openapi/uplimit-session-api-openapi.yml
- filename: uplimit-user-api-openapi.yml
  format: yaml
  label: Uplimit User API
  slug: uplimit-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uplimit/openapi/uplimit-user-api-openapi.yml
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
  domain: uplimit.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Apr  7 23:59:59 2027 GMT
  host: uplimit.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Uplimit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Uplimit, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Uplimit
provider_slug: uplimit
slug: uplimit-domain-security
source_filename: uplimit-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: uplimit.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  7 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: uplimit.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/uplimit/security/uplimit-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Future Of Work
- Learning
- Education
- Training
- Artificial Intelligence
- Corporate Training
---
