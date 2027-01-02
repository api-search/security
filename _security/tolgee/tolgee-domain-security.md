---
api_specs:
- filename: tolgee-api-keys-api-openapi.yml
  format: yaml
  label: Tolgee API Keys API
  slug: tolgee-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tolgee/openapi/tolgee-api-keys-api-openapi.yml
- filename: tolgee-import-export-api-openapi.yml
  format: yaml
  label: Tolgee Import/Export API
  slug: tolgee-import-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tolgee/openapi/tolgee-import-export-api-openapi.yml
- filename: tolgee-keys-api-openapi.yml
  format: yaml
  label: Tolgee Keys API
  slug: tolgee-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tolgee/openapi/tolgee-keys-api-openapi.yml
- filename: tolgee-languages-api-openapi.yml
  format: yaml
  label: Tolgee Languages API
  slug: tolgee-languages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tolgee/openapi/tolgee-languages-api-openapi.yml
- filename: tolgee-projects-api-openapi.yml
  format: yaml
  label: Tolgee Projects API
  slug: tolgee-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tolgee/openapi/tolgee-projects-api-openapi.yml
- filename: tolgee-screenshots-api-openapi.yml
  format: yaml
  label: Tolgee Screenshots API
  slug: tolgee-screenshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tolgee/openapi/tolgee-screenshots-api-openapi.yml
- filename: tolgee-translations-api-openapi.yml
  format: yaml
  label: Tolgee Translations API
  slug: tolgee-translations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tolgee/openapi/tolgee-translations-api-openapi.yml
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
  domain: tolgee.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 29 13:33:16 2027 GMT
  host: tolgee.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 20 22:03:41 2027 GMT
  host: docs.tolgee.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 19 11:23:08 2027 GMT
  host: app.tolgee.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Tolgee Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tolgee, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Tolgee
provider_slug: tolgee
slug: tolgee-domain-security
source_filename: tolgee-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tolgee.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 13:33:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.tolgee.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 22:03:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.tolgee.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 11:23:08 2027 GMT\n  hsts: false\ndomains:\n- domain: tolgee.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/tolgee/security/tolgee-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Localization
- i18n
- Translation
- Open Source
- Developer Tools
- Internationalization
---
