---
api_specs:
- filename: turso-auth-api-openapi.yml
  format: yaml
  label: Turso Auth API
  slug: turso-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turso/openapi/turso-auth-api-openapi.yml
- filename: turso-locations-api-openapi.yml
  format: yaml
  label: Turso Locations API
  slug: turso-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turso/openapi/turso-locations-api-openapi.yml
- filename: turso-organizations-api-openapi.yml
  format: yaml
  label: Turso Organizations API
  slug: turso-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turso/openapi/turso-organizations-api-openapi.yml
- filename: turso-user-api-openapi.yml
  format: yaml
  label: Turso User API
  slug: turso-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turso/openapi/turso-user-api-openapi.yml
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
  domain: turso.tech
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 22 01:56:25 2027 GMT
  host: turso.tech
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 12:16:56 2027 GMT
  host: docs.turso.tech
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  8 04:34:08 2027 GMT
  host: api.turso.tech
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Turso Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Turso, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Turso
provider_slug: turso
slug: turso-domain-security
source_filename: turso-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: turso.tech\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 01:56:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.turso.tech\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 12:16:56 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.turso.tech\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  8 04:34:08 2027 GMT\n  hsts: null\ndomains:\n- domain: turso.tech\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/turso/security/turso-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Database
- Edge Computing
- SQLite
- Developer Tools
- Multi-Tenant
- AI Agents
---
