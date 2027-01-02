---
api_specs:
- filename: api-fiddle-export-api-openapi.yml
  format: yaml
  label: API-Fiddle Export API
  slug: api-fiddle-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-fiddle/openapi/api-fiddle-export-api-openapi.yml
- filename: api-fiddle-projects-api-openapi.yml
  format: yaml
  label: API-Fiddle Projects API
  slug: api-fiddle-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-fiddle/openapi/api-fiddle-projects-api-openapi.yml
- filename: api-fiddle-sharing-api-openapi.yml
  format: yaml
  label: API-Fiddle Sharing API
  slug: api-fiddle-sharing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-fiddle/openapi/api-fiddle-sharing-api-openapi.yml
- filename: api-fiddle-specifications-api-openapi.yml
  format: yaml
  label: API-Fiddle Specifications API
  slug: api-fiddle-specifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-fiddle/openapi/api-fiddle-specifications-api-openapi.yml
- filename: api-fiddle-workspaces-api-openapi.yml
  format: yaml
  label: API-Fiddle Workspaces API
  slug: api-fiddle-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api-fiddle/openapi/api-fiddle-workspaces-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: api-fiddle.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 14:21:09 2027 GMT
  host: api-fiddle.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  9 19:02:43 2027 GMT
  host: api.api-fiddle.com
  hsts: false
  https: true
  https_record:
    alpn:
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
name: API-Fiddle Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for API-Fiddle, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: API-Fiddle
provider_slug: api-fiddle
slug: api-fiddle-domain-security
source_filename: api-fiddle-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: api-fiddle.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 14:21:09 2027 GMT\n  hsts: false\n- host: api.api-fiddle.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 19:02:43 2027 GMT\n  hsts: false\ndomains:\n- domain: api-fiddle.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/api-fiddle/security/api-fiddle-domain-security.yml
summary_line: TLSv1.3
tags:
- API Design
- OpenAPI
- Collaboration
- Documentation
- Platform
- Developer Tools
---
