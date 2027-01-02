---
api_specs:
- filename: bitbybit-dev-cad-operations-api-openapi.yml
  format: yaml
  label: bitbybit-dev CAD Operations API
  slug: bitbybit-dev-cad-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitbybit-dev/openapi/bitbybit-dev-cad-operations-api-openapi.yml
- filename: bitbybit-dev-convert-api-openapi.yml
  format: yaml
  label: bitbybit-dev Convert API
  slug: bitbybit-dev-convert-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitbybit-dev/openapi/bitbybit-dev-convert-api-openapi.yml
- filename: bitbybit-dev-files-api-openapi.yml
  format: yaml
  label: bitbybit-dev Files API
  slug: bitbybit-dev-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitbybit-dev/openapi/bitbybit-dev-files-api-openapi.yml
- filename: bitbybit-dev-health-api-openapi.yml
  format: yaml
  label: bitbybit-dev Health API
  slug: bitbybit-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitbybit-dev/openapi/bitbybit-dev-health-api-openapi.yml
- filename: bitbybit-dev-models-api-openapi.yml
  format: yaml
  label: bitbybit-dev Models API
  slug: bitbybit-dev-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitbybit-dev/openapi/bitbybit-dev-models-api-openapi.yml
- filename: bitbybit-dev-models-dragon-cup-api-openapi.yml
  format: yaml
  label: bitbybit-dev Models - Dragon Cup API
  slug: bitbybit-dev-models-dragon-cup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitbybit-dev/openapi/bitbybit-dev-models-dragon-cup-api-openapi.yml
- filename: bitbybit-dev-models-phone-nest-api-openapi.yml
  format: yaml
  label: bitbybit-dev Models - Phone Nest API
  slug: bitbybit-dev-models-phone-nest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitbybit-dev/openapi/bitbybit-dev-models-phone-nest-api-openapi.yml
- filename: bitbybit-dev-sheet-metal-api-openapi.yml
  format: yaml
  label: bitbybit-dev Sheet Metal API
  slug: bitbybit-dev-sheet-metal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitbybit-dev/openapi/bitbybit-dev-sheet-metal-api-openapi.yml
- filename: bitbybit-dev-tasks-api-openapi.yml
  format: yaml
  label: bitbybit-dev Tasks API
  slug: bitbybit-dev-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitbybit-dev/openapi/bitbybit-dev-tasks-api-openapi.yml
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
  domain: bitbybit.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 16:05:31 2027 GMT
  host: bitbybit.dev
  hsts: false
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
- cert_expires: Jan 24 18:42:54 2027 GMT
  host: learn.bitbybit.dev
  hsts: false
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
- cert_expires: Feb  8 16:05:31 2027 GMT
  host: api.bitbybit.dev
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: bitbybit-dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for bitbybit-dev, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: bitbybit-dev
provider_slug: bitbybit-dev
slug: bitbybit-dev-domain-security
source_filename: bitbybit-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bitbybit.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 16:05:31 2027 GMT\n  hsts: false\n- host: learn.bitbybit.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 18:42:54 2027 GMT\n  hsts: false\n- host: api.bitbybit.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 16:05:31 2027 GMT\n  hsts: null\ndomains:\n- domain: bitbybit.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bitbybit-dev/security/bitbybit-dev-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- 3D CAD
- TypeScript
- Platform
- Creative Coding
- Modeling
---
