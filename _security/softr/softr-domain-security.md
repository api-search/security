---
api_specs:
- filename: softr-databases-api-openapi.yml
  format: yaml
  label: Softr Databases API
  slug: softr-databases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/softr/openapi/softr-databases-api-openapi.yml
- filename: softr-records-api-openapi.yml
  format: yaml
  label: Softr Records API
  slug: softr-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/softr/openapi/softr-records-api-openapi.yml
- filename: softr-users-api-openapi.yml
  format: yaml
  label: Softr Users API
  slug: softr-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/softr/openapi/softr-users-api-openapi.yml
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
  domain: softr.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
  - microsoft
  - openai
  - stripe
  - zoom
hosts:
- cert_expires: Mar 11 22:27:36 2027 GMT
  host: www.softr.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 31 18:33:46 2027 GMT
  host: docs.softr.io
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
- cert_expires: Mar 11 22:27:36 2027 GMT
  host: studio-api.softr.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Softr Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Softr, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Softr
provider_slug: softr
slug: softr-domain-security
source_filename: softr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.softr.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 22:27:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.softr.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 18:33:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: studio-api.softr.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 22:27:36 2027 GMT\n  hsts: null\ndomains:\n- domain: softr.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - hubspot\n  - microsoft\n  - openai\n  - stripe\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/softr/security/softr-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- No-Code
- App Builder
- Client Portals
- User Management
- Database
---
