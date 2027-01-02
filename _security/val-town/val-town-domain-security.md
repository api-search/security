---
api_specs:
- filename: val-town-alias-api-openapi.yml
  format: yaml
  label: Val Town Alias API
  slug: val-town-alias-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/val-town/openapi/val-town-alias-api-openapi.yml
- filename: val-town-blobs-api-openapi.yml
  format: yaml
  label: Val Town Blobs API
  slug: val-town-blobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/val-town/openapi/val-town-blobs-api-openapi.yml
- filename: val-town-connections-api-openapi.yml
  format: yaml
  label: Val Town Connections API
  slug: val-town-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/val-town/openapi/val-town-connections-api-openapi.yml
- filename: val-town-emails-api-openapi.yml
  format: yaml
  label: Val Town Emails API
  slug: val-town-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/val-town/openapi/val-town-emails-api-openapi.yml
- filename: val-town-files-api-openapi.yml
  format: yaml
  label: Val Town Files API
  slug: val-town-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/val-town/openapi/val-town-files-api-openapi.yml
- filename: val-town-me-api-openapi.yml
  format: yaml
  label: Val Town Me API
  slug: val-town-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/val-town/openapi/val-town-me-api-openapi.yml
- filename: val-town-orgs-api-openapi.yml
  format: yaml
  label: Val Town Orgs API
  slug: val-town-orgs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/val-town/openapi/val-town-orgs-api-openapi.yml
- filename: val-town-sqlite-api-openapi.yml
  format: yaml
  label: Val Town Sqlite API
  slug: val-town-sqlite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/val-town/openapi/val-town-sqlite-api-openapi.yml
- filename: val-town-telemetry-api-openapi.yml
  format: yaml
  label: Val Town Telemetry API
  slug: val-town-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/val-town/openapi/val-town-telemetry-api-openapi.yml
- filename: val-town-users-api-openapi.yml
  format: yaml
  label: Val Town Users API
  slug: val-town-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/val-town/openapi/val-town-users-api-openapi.yml
- filename: val-town-vals-api-openapi.yml
  format: yaml
  label: Val Town Vals API
  slug: val-town-vals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/val-town/openapi/val-town-vals-api-openapi.yml
- filename: val-town-envvargroups-api-openapi.yml
  format: yaml
  label: Val Town Env Var Groups API
  slug: val-town-envvargroups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/val-town/openapi/val-town-envvargroups-api-openapi.yml
- filename: val-town-val-api-openapi.yml
  format: yaml
  label: Val Town Val API
  slug: val-town-val-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/val-town/openapi/val-town-val-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: val.town
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
hosts:
- cert_expires: Feb  2 13:55:31 2027 GMT
  host: www.val.town
  hsts: true
  hsts_max_age: 2592000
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
- cert_expires: Feb  8 15:54:09 2027 GMT
  host: docs.val.town
  hsts: true
  hsts_max_age: 2592000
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
- cert_expires: Feb  2 02:09:25 2027 GMT
  host: api.val.town
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Val Town Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Val Town, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Val Town
provider_slug: val-town
slug: val-town-domain-security
source_filename: val-town-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.val.town\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 13:55:31 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: docs.val.town\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 15:54:09 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: api.val.town\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 02:09:25 2027 GMT\n  hsts: null\ndomains:\n- domain: val.town\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - ahrefs\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/val-town/security/val-town-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Developer Tools
- Serverless
- JavaScript
- TypeScript
- Social Coding
- HTTP Endpoints
- Cron Jobs
- Email
- SQLite
- Blob Storage
---
