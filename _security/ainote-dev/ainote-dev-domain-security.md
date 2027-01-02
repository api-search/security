---
api_specs:
- filename: ainote-dev-dev-docs-api-openapi.yml
  format: yaml
  label: ainote Dev Docs API
  slug: ainote-dev-dev-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ainote-dev/openapi/ainote-dev-dev-docs-api-openapi.yml
- filename: ainote-dev-handoffs-api-openapi.yml
  format: yaml
  label: ainote Handoffs API
  slug: ainote-dev-handoffs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ainote-dev/openapi/ainote-dev-handoffs-api-openapi.yml
- filename: ainote-dev-misc-api-openapi.yml
  format: yaml
  label: ainote Misc API
  slug: ainote-dev-misc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ainote-dev/openapi/ainote-dev-misc-api-openapi.yml
- filename: ainote-dev-onboarding-api-openapi.yml
  format: yaml
  label: ainote Onboarding API
  slug: ainote-dev-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ainote-dev/openapi/ainote-dev-onboarding-api-openapi.yml
- filename: ainote-dev-sync-api-openapi.yml
  format: yaml
  label: ainote Sync API
  slug: ainote-dev-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ainote-dev/openapi/ainote-dev-sync-api-openapi.yml
- filename: ainote-dev-tasks-api-openapi.yml
  format: yaml
  label: ainote Tasks API
  slug: ainote-dev-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ainote-dev/openapi/ainote-dev-tasks-api-openapi.yml
- filename: ainote-dev-vaults-api-openapi.yml
  format: yaml
  label: ainote Vaults API
  slug: ainote-dev-vaults-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ainote-dev/openapi/ainote-dev-vaults-api-openapi.yml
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
  domain: ainote.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Feb 11 11:13:49 2027 GMT
  host: ainote.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 20:53:25 2027 GMT
  host: docs.ainote.dev
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 31 07:04:59 2027 GMT
  host: api.ainote.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ainote Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ainote, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: ainote
provider_slug: ainote-dev
slug: ainote-dev-domain-security
source_filename: ainote-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ainote.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 11:13:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.ainote.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 20:53:25 2027 GMT\n  hsts: false\n- host: api.ainote.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 07:04:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: ainote.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  - openai\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ainote-dev/security/ainote-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Productivity
- Note Taking
- Task Management
- Mobile
---
