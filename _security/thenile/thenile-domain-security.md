---
api_specs:
- filename: thenile-auth-api-openapi.yml
  format: yaml
  label: Nile Auth API
  slug: thenile-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thenile/openapi/thenile-auth-api-openapi.yml
- filename: thenile-authentication-api-openapi.yml
  format: yaml
  label: Nile Authentication API
  slug: thenile-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thenile/openapi/thenile-authentication-api-openapi.yml
- filename: thenile-compute-api-openapi.yml
  format: yaml
  label: Nile Compute API
  slug: thenile-compute-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thenile/openapi/thenile-compute-api-openapi.yml
- filename: thenile-credentials-api-openapi.yml
  format: yaml
  label: Nile Credentials API
  slug: thenile-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thenile/openapi/thenile-credentials-api-openapi.yml
- filename: thenile-databases-api-openapi.yml
  format: yaml
  label: Nile Databases API
  slug: thenile-databases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thenile/openapi/thenile-databases-api-openapi.yml
- filename: thenile-developers-api-openapi.yml
  format: yaml
  label: Nile Developers API
  slug: thenile-developers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thenile/openapi/thenile-developers-api-openapi.yml
- filename: thenile-internal-api-openapi.yml
  format: yaml
  label: Nile Internal API
  slug: thenile-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thenile/openapi/thenile-internal-api-openapi.yml
- filename: thenile-tenants-api-openapi.yml
  format: yaml
  label: Nile Tenants API
  slug: thenile-tenants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thenile/openapi/thenile-tenants-api-openapi.yml
- filename: thenile-users-api-openapi.yml
  format: yaml
  label: Nile Users API
  slug: thenile-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thenile/openapi/thenile-users-api-openapi.yml
- filename: thenile-workspaces-api-openapi.yml
  format: yaml
  label: Nile Workspaces API
  slug: thenile-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thenile/openapi/thenile-workspaces-api-openapi.yml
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
  domain: thenile.dev
  mta_sts: false
  mx: 6
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 31 20:19:13 2027 GMT
  host: www.thenile.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 30 23:59:59 2027 GMT
  host: global.thenile.dev
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Mar  3 18:41:08 2027 GMT
  host: us-west-2.api.thenile.dev
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Nile Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nile, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Nile
provider_slug: thenile
slug: thenile-domain-security
source_filename: thenile-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.thenile.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 20:19:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: global.thenile.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 30 23:59:59 2027 GMT\n  hsts: null\n- host: us-west-2.api.thenile.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 18:41:08 2027 GMT\n  hsts: null\ndomains:\n- domain: thenile.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thenile/security/thenile-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Database
- PostgreSQL
- Serverless
- Multi-Tenant
- Authentication
- B2B SaaS
---
