---
api_specs:
- filename: localazy-export-api-openapi.yml
  format: yaml
  label: Localazy Export API
  slug: localazy-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/localazy/openapi/localazy-export-api-openapi.yml
- filename: localazy-files-api-openapi.yml
  format: yaml
  label: Localazy Files API
  slug: localazy-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/localazy/openapi/localazy-files-api-openapi.yml
- filename: localazy-import-api-openapi.yml
  format: yaml
  label: Localazy Import API
  slug: localazy-import-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/localazy/openapi/localazy-import-api-openapi.yml
- filename: localazy-projects-api-openapi.yml
  format: yaml
  label: Localazy Projects API
  slug: localazy-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/localazy/openapi/localazy-projects-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: localazy.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Feb  2 16:21:32 2027 GMT
  host: localazy.com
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
- cert_expires: Feb 17 02:04:51 2027 GMT
  host: api.localazy.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Localazy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Localazy, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Localazy
provider_slug: localazy
slug: localazy-domain-security
source_filename: localazy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: localazy.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 16:21:32 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: api.localazy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 02:04:51 2027 GMT\n  hsts: null\ndomains:\n- domain: localazy.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/localazy/security/localazy-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Localization
- Translation
- Internationalization
- i18n
- L10n
- Translation Management
---
