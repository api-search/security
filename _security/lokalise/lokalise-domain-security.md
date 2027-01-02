---
api_specs:
- filename: lokalise-files-api-openapi.yml
  format: yaml
  label: Lokalise Files API
  slug: lokalise-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lokalise/openapi/lokalise-files-api-openapi.yml
- filename: lokalise-keys-api-openapi.yml
  format: yaml
  label: Lokalise Keys API
  slug: lokalise-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lokalise/openapi/lokalise-keys-api-openapi.yml
- filename: lokalise-projects-api-openapi.yml
  format: yaml
  label: Lokalise Projects API
  slug: lokalise-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lokalise/openapi/lokalise-projects-api-openapi.yml
- filename: lokalise-branches-api-openapi.yml
  format: yaml
  label: Lokalise Branches API
  slug: lokalise-branches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lokalise/openapi/lokalise-branches-api-openapi.yml
- filename: lokalise-comments-api-openapi.yml
  format: yaml
  label: Lokalise Comments API
  slug: lokalise-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lokalise/openapi/lokalise-comments-api-openapi.yml
- filename: lokalise-languages-api-openapi.yml
  format: yaml
  label: Lokalise Languages API
  slug: lokalise-languages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lokalise/openapi/lokalise-languages-api-openapi.yml
- filename: lokalise-queued-processes-api-openapi.yml
  format: yaml
  label: Lokalise Queued Processes API
  slug: lokalise-queued-processes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lokalise/openapi/lokalise-queued-processes-api-openapi.yml
- filename: lokalise-screenshots-api-openapi.yml
  format: yaml
  label: Lokalise Screenshots API
  slug: lokalise-screenshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lokalise/openapi/lokalise-screenshots-api-openapi.yml
- filename: lokalise-tasks-api-openapi.yml
  format: yaml
  label: Lokalise Tasks API
  slug: lokalise-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lokalise/openapi/lokalise-tasks-api-openapi.yml
- filename: lokalise-translations-api-openapi.yml
  format: yaml
  label: Lokalise Translations API
  slug: lokalise-translations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lokalise/openapi/lokalise-translations-api-openapi.yml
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
  domain: lokalise.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jul  2 17:05:46 2027 GMT
  host: lokalise.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 23:57:43 2027 GMT
  host: developers.lokalise.com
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
- cert_expires: Feb  6 23:59:59 2027 GMT
  host: api.lokalise.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Lokalise Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lokalise, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Lokalise
provider_slug: lokalise
slug: lokalise-domain-security
source_filename: lokalise-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lokalise.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  2 17:05:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.lokalise.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 23:57:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.lokalise.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: lokalise.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lokalise/security/lokalise-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Localization
- Translation
- TMS
- AI Machine Translation
- REST
- Developer Tools
---
