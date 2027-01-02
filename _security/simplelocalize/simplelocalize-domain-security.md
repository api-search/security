---
api_specs:
- filename: simplelocalize-customers-api-openapi.yml
  format: yaml
  label: SimpleLocalize Customers API
  slug: simplelocalize-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplelocalize/openapi/simplelocalize-customers-api-openapi.yml
- filename: simplelocalize-export-api-openapi.yml
  format: yaml
  label: SimpleLocalize Export API
  slug: simplelocalize-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplelocalize/openapi/simplelocalize-export-api-openapi.yml
- filename: simplelocalize-import-api-openapi.yml
  format: yaml
  label: SimpleLocalize Import API
  slug: simplelocalize-import-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplelocalize/openapi/simplelocalize-import-api-openapi.yml
- filename: simplelocalize-languages-api-openapi.yml
  format: yaml
  label: SimpleLocalize Languages API
  slug: simplelocalize-languages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplelocalize/openapi/simplelocalize-languages-api-openapi.yml
- filename: simplelocalize-projects-api-openapi.yml
  format: yaml
  label: SimpleLocalize Projects API
  slug: simplelocalize-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplelocalize/openapi/simplelocalize-projects-api-openapi.yml
- filename: simplelocalize-publication-api-openapi.yml
  format: yaml
  label: SimpleLocalize Publication API
  slug: simplelocalize-publication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplelocalize/openapi/simplelocalize-publication-api-openapi.yml
- filename: simplelocalize-translations-api-openapi.yml
  format: yaml
  label: SimpleLocalize Translations API
  slug: simplelocalize-translations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplelocalize/openapi/simplelocalize-translations-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: simplelocalize.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - google
hosts:
- cert_expires: Feb  5 23:07:36 2027 GMT
  host: simplelocalize.io
  hsts: false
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
- cert_expires: Feb  5 23:07:36 2027 GMT
  host: api.simplelocalize.io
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: SimpleLocalize Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SimpleLocalize, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: SimpleLocalize
provider_slug: simplelocalize
slug: simplelocalize-domain-security
source_filename: simplelocalize-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: simplelocalize.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 23:07:36 2027 GMT\n  hsts: false\n- host: api.simplelocalize.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 23:07:36 2027 GMT\n  hsts: null\ndomains:\n- domain: simplelocalize.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/simplelocalize/security/simplelocalize-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Localization
- Translation
- Internationalization
---
