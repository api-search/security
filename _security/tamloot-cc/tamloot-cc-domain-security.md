---
api_specs:
- filename: tamloot-cc-account-api-openapi.yml
  format: yaml
  label: Tamloot Account API
  slug: tamloot-cc-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamloot-cc/openapi/tamloot-cc-account-api-openapi.yml
- filename: tamloot-cc-changes-api-openapi.yml
  format: yaml
  label: Tamloot Changes API
  slug: tamloot-cc-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamloot-cc/openapi/tamloot-cc-changes-api-openapi.yml
- filename: tamloot-cc-contacts-api-openapi.yml
  format: yaml
  label: Tamloot Contacts API
  slug: tamloot-cc-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamloot-cc/openapi/tamloot-cc-contacts-api-openapi.yml
- filename: tamloot-cc-health-api-openapi.yml
  format: yaml
  label: Tamloot Health API
  slug: tamloot-cc-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamloot-cc/openapi/tamloot-cc-health-api-openapi.yml
- filename: tamloot-cc-me-api-openapi.yml
  format: yaml
  label: Tamloot Me API
  slug: tamloot-cc-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamloot-cc/openapi/tamloot-cc-me-api-openapi.yml
- filename: tamloot-cc-notes-api-openapi.yml
  format: yaml
  label: Tamloot Notes API
  slug: tamloot-cc-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamloot-cc/openapi/tamloot-cc-notes-api-openapi.yml
- filename: tamloot-cc-read-api-api-openapi.yml
  format: yaml
  label: Tamloot Read API
  slug: tamloot-cc-read-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamloot-cc/openapi/tamloot-cc-read-api-api-openapi.yml
- filename: tamloot-cc-service-api-openapi.yml
  format: yaml
  label: Tamloot Service API
  slug: tamloot-cc-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamloot-cc/openapi/tamloot-cc-service-api-openapi.yml
- filename: tamloot-cc-sessions-api-openapi.yml
  format: yaml
  label: Tamloot Sessions API
  slug: tamloot-cc-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamloot-cc/openapi/tamloot-cc-sessions-api-openapi.yml
- filename: tamloot-cc-tasks-api-openapi.yml
  format: yaml
  label: Tamloot Tasks API
  slug: tamloot-cc-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamloot-cc/openapi/tamloot-cc-tasks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tamloot.cc
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
  - zoom
hosts:
- cert_expires: Mar 13 13:06:28 2027 GMT
  host: tamloot.cc
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 01:51:40 2027 GMT
  host: api.tamloot.cc
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Tamloot Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tamloot, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Tamloot
provider_slug: tamloot-cc
slug: tamloot-cc-domain-security
source_filename: tamloot-cc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tamloot.cc\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 13:06:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.tamloot.cc\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 01:51:40 2027 GMT\n  hsts: null\ndomains:\n- domain: tamloot.cc\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  - zoom\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tamloot-cc/security/tamloot-cc-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- CRM
- Business
- Productivity
- Small Business
---
