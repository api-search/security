---
api_specs:
- filename: folk-companies-api-openapi.yml
  format: yaml
  label: Folk Companies API
  slug: folk-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/folk/openapi/folk-companies-api-openapi.yml
- filename: folk-deals-api-openapi.yml
  format: yaml
  label: Folk Deals API
  slug: folk-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/folk/openapi/folk-deals-api-openapi.yml
- filename: folk-groups-api-openapi.yml
  format: yaml
  label: Folk Groups API
  slug: folk-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/folk/openapi/folk-groups-api-openapi.yml
- filename: folk-interactions-api-openapi.yml
  format: yaml
  label: Folk Interactions API
  slug: folk-interactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/folk/openapi/folk-interactions-api-openapi.yml
- filename: folk-notes-api-openapi.yml
  format: yaml
  label: Folk Notes API
  slug: folk-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/folk/openapi/folk-notes-api-openapi.yml
- filename: folk-people-api-openapi.yml
  format: yaml
  label: Folk People API
  slug: folk-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/folk/openapi/folk-people-api-openapi.yml
- filename: folk-reminders-api-openapi.yml
  format: yaml
  label: Folk Reminders API
  slug: folk-reminders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/folk/openapi/folk-reminders-api-openapi.yml
- filename: folk-users-api-openapi.yml
  format: yaml
  label: Folk Users API
  slug: folk-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/folk/openapi/folk-users-api-openapi.yml
- filename: folk-webhooks-api-openapi.yml
  format: yaml
  label: Folk Webhooks API
  slug: folk-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/folk/openapi/folk-webhooks-api-openapi.yml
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
  domain: folk.app
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - openai
hosts:
- cert_expires: Feb  9 20:03:54 2027 GMT
  host: www.folk.app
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
- cert_expires: Jan 28 05:23:06 2027 GMT
  host: developer.folk.app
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
- cert_expires: Apr  8 23:59:59 2027 GMT
  host: api.folk.app
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Folk Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Folk, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Folk
provider_slug: folk
slug: folk-domain-security
source_filename: folk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.folk.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 20:03:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.folk.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 05:23:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.folk.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  8 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: folk.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n \
  \ mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/folk/security/folk-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- CRM
- Contacts
- Pipelines
- Sales
- Relationships
- Notes
- Deals
- Webhook
---
