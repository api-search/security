---
api_specs:
- filename: trail-areas-api-openapi.yml
  format: yaml
  label: Trail Areas API
  slug: trail-areas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trail/openapi/trail-areas-api-openapi.yml
- filename: trail-scores-api-openapi.yml
  format: yaml
  label: Trail Scores API
  slug: trail-scores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trail/openapi/trail-scores-api-openapi.yml
- filename: trail-sites-api-openapi.yml
  format: yaml
  label: Trail Sites API
  slug: trail-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trail/openapi/trail-sites-api-openapi.yml
- filename: trail-tags-api-openapi.yml
  format: yaml
  label: Trail Tags API
  slug: trail-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trail/openapi/trail-tags-api-openapi.yml
- filename: trail-task-instances-api-openapi.yml
  format: yaml
  label: Trail Task Instances API
  slug: trail-task-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trail/openapi/trail-task-instances-api-openapi.yml
- filename: trail-task-reports-api-openapi.yml
  format: yaml
  label: Trail Task Reports API
  slug: trail-task-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trail/openapi/trail-task-reports-api-openapi.yml
- filename: trail-task-templates-api-openapi.yml
  format: yaml
  label: Trail Task Templates API
  slug: trail-task-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trail/openapi/trail-task-templates-api-openapi.yml
- filename: trail-tasks-api-openapi.yml
  format: yaml
  label: Trail Tasks API
  slug: trail-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trail/openapi/trail-tasks-api-openapi.yml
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
  domain: trailapp.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Mar  9 16:09:28 2027 GMT
  host: trailapp.com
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
- cert_expires: Mar  9 16:09:28 2027 GMT
  host: web.trailapp.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  9 16:09:28 2027 GMT
  host: us.trailapp.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Trail Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Trail, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Trail
provider_slug: trail
slug: trail-domain-security
source_filename: trail-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: trailapp.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 16:09:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: web.trailapp.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 16:09:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: us.trailapp.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 16:09:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: trailapp.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trail/security/trail-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Hospitality
- Checklists
- Task Management
- Compliance
- Food Safety
---
