---
api_specs:
- filename: mosaic-app-members-api-openapi.yml
  format: yaml
  label: Mosaic Members API
  slug: mosaic-app-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mosaic-app/openapi/mosaic-app-members-api-openapi.yml
- filename: mosaic-app-projects-api-openapi.yml
  format: yaml
  label: Mosaic Projects API
  slug: mosaic-app-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mosaic-app/openapi/mosaic-app-projects-api-openapi.yml
- filename: mosaic-app-tasks-api-openapi.yml
  format: yaml
  label: Mosaic Tasks API
  slug: mosaic-app-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mosaic-app/openapi/mosaic-app-tasks-api-openapi.yml
- filename: mosaic-app-time-entries-api-openapi.yml
  format: yaml
  label: Mosaic Time Entries API
  slug: mosaic-app-time-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mosaic-app/openapi/mosaic-app-time-entries-api-openapi.yml
- filename: mosaic-app-work-plans-api-openapi.yml
  format: yaml
  label: Mosaic Work Plans API
  slug: mosaic-app-work-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mosaic-app/openapi/mosaic-app-work-plans-api-openapi.yml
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
  domain: mosaicapp.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - miro
  - notion
  - stripe
hosts:
- cert_expires: Feb 10 23:41:07 2027 GMT
  host: mosaicapp.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 18 19:45:46 2027 GMT
  host: readme.mosaicapp.com
  hsts: false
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
- cert_expires: Apr 14 23:59:59 2027 GMT
  host: api-server.prod.prod.us-east-1.mosaicapp.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Mosaic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mosaic, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Mosaic
provider_slug: mosaic-app
slug: mosaic-app-domain-security
source_filename: mosaic-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mosaicapp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 23:41:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: readme.mosaicapp.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 19:45:46 2027 GMT\n  hsts: false\n- host: api-server.prod.prod.us-east-1.mosaicapp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 14 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: mosaicapp.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - miro\n  - notion\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mosaic-app/security/mosaic-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Resource Management
- Workforce Planning
- Project Management
- AEC
- Professional Services
- Time Tracking
- Forecasting
- AI Assistant
- Integration Platform
- Fortune 500
---
