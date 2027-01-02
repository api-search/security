---
api_specs:
- filename: tally-forms-api-openapi.yml
  format: yaml
  label: Tally Forms API
  slug: tally-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tally/openapi/tally-forms-api-openapi.yml
- filename: tally-organization-api-openapi.yml
  format: yaml
  label: Tally Organization API
  slug: tally-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tally/openapi/tally-organization-api-openapi.yml
- filename: tally-submissions-api-openapi.yml
  format: yaml
  label: Tally Submissions API
  slug: tally-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tally/openapi/tally-submissions-api-openapi.yml
- filename: tally-users-api-openapi.yml
  format: yaml
  label: Tally Users API
  slug: tally-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tally/openapi/tally-users-api-openapi.yml
- filename: tally-webhooks-api-openapi.yml
  format: yaml
  label: Tally Webhooks API
  slug: tally-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tally/openapi/tally-webhooks-api-openapi.yml
- filename: tally-workspaces-api-openapi.yml
  format: yaml
  label: Tally Workspaces API
  slug: tally-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tally/openapi/tally-workspaces-api-openapi.yml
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
  domain: tally.so
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Feb 23 09:09:51 2027 GMT
  host: tally.so
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  2 03:43:41 2027 GMT
  host: developers.tally.so
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb 23 09:09:51 2027 GMT
  host: api.tally.so
  hsts: null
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
name: Tally Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tally, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Tally
provider_slug: tally
slug: tally-domain-security
source_filename: tally-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tally.so\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 09:09:51 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: developers.tally.so\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 03:43:41 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.tally.so\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 09:09:51 2027 GMT\n  hsts: null\ndomains:\n- domain: tally.so\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n\
  \  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tally/security/tally-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Forms
- Surveys
- No-Code
- Free
- Notion-style
- Webhook
- MCP
- Accounting
---
