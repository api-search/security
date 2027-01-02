---
api_specs:
- filename: hubilo-event-api-openapi.yml
  format: yaml
  label: hubilo Event API
  slug: hubilo-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubilo/openapi/hubilo-event-api-openapi.yml
- filename: hubilo-exhibitor-api-openapi.yml
  format: yaml
  label: hubilo Exhibitor API
  slug: hubilo-exhibitor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubilo/openapi/hubilo-exhibitor-api-openapi.yml
- filename: hubilo-organiser-api-openapi.yml
  format: yaml
  label: hubilo Organiser API
  slug: hubilo-organiser-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubilo/openapi/hubilo-organiser-api-openapi.yml
- filename: hubilo-session-api-openapi.yml
  format: yaml
  label: hubilo Session API
  slug: hubilo-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubilo/openapi/hubilo-session-api-openapi.yml
- filename: hubilo-speaker-api-openapi.yml
  format: yaml
  label: hubilo Speaker API
  slug: hubilo-speaker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubilo/openapi/hubilo-speaker-api-openapi.yml
- filename: hubilo-upload-media-api-openapi.yml
  format: yaml
  label: hubilo Upload Media API
  slug: hubilo-upload-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubilo/openapi/hubilo-upload-media-api-openapi.yml
- filename: hubilo-user-api-openapi.yml
  format: yaml
  label: hubilo User API
  slug: hubilo-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubilo/openapi/hubilo-user-api-openapi.yml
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
  domain: hubilo.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - atlassian
  - google
  - postman
hosts:
- host: hubilo.com
  https: false
  https_record:
    present: false
- cert_expires: Feb  9 08:14:15 2027 GMT
  host: developer.hubilo.com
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
- cert_expires: Mar  1 23:59:59 2027 GMT
  host: api.hubilo.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: hubilo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for hubilo, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: hubilo
provider_slug: hubilo
slug: hubilo-domain-security
source_filename: hubilo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hubilo.com\n  https_record:\n    present: false\n  https: false\n- host: developer.hubilo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 08:14:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.hubilo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  1 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: hubilo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - atlassian\n  - google\n  - postman\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/hubilo/security/hubilo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Event
- Virtual Events
- Webinars
- Event Management
- Hybrid Events
- Attendee Engagement
---
