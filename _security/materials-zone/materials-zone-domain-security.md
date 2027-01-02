---
api_specs:
- filename: materials-zone-files-api-openapi.yml
  format: yaml
  label: Materials Zone Files API
  slug: materials-zone-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/materials-zone/openapi/materials-zone-files-api-openapi.yml
- filename: materials-zone-folders-api-openapi.yml
  format: yaml
  label: Materials Zone Folders API
  slug: materials-zone-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/materials-zone/openapi/materials-zone-folders-api-openapi.yml
- filename: materials-zone-items-api-openapi.yml
  format: yaml
  label: Materials Zone Items API
  slug: materials-zone-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/materials-zone/openapi/materials-zone-items-api-openapi.yml
- filename: materials-zone-jobs-api-openapi.yml
  format: yaml
  label: Materials Zone Jobs API
  slug: materials-zone-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/materials-zone/openapi/materials-zone-jobs-api-openapi.yml
- filename: materials-zone-measurements-api-openapi.yml
  format: yaml
  label: Materials Zone Measurements API
  slug: materials-zone-measurements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/materials-zone/openapi/materials-zone-measurements-api-openapi.yml
- filename: materials-zone-parameters-api-openapi.yml
  format: yaml
  label: Materials Zone Parameters API
  slug: materials-zone-parameters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/materials-zone/openapi/materials-zone-parameters-api-openapi.yml
- filename: materials-zone-parsers-api-openapi.yml
  format: yaml
  label: Materials Zone Parsers API
  slug: materials-zone-parsers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/materials-zone/openapi/materials-zone-parsers-api-openapi.yml
- filename: materials-zone-protocols-api-openapi.yml
  format: yaml
  label: Materials Zone Protocols API
  slug: materials-zone-protocols-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/materials-zone/openapi/materials-zone-protocols-api-openapi.yml
- filename: materials-zone-tables-api-openapi.yml
  format: yaml
  label: Materials Zone Tables API
  slug: materials-zone-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/materials-zone/openapi/materials-zone-tables-api-openapi.yml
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
  domain: materials.zone
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - globalsign
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb 10 15:38:51 2027 GMT
  host: www.materials.zone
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
- cert_expires: Feb 11 09:17:27 2027 GMT
  host: developer.materials.zone
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 11 09:17:27 2027 GMT
  host: api.materials.zone
  hsts: null
  https: true
  https_record:
    alpn:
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
name: Materials Zone Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Materials Zone, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Materials Zone
provider_slug: materials-zone
slug: materials-zone-domain-security
source_filename: materials-zone-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.materials.zone\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 15:38:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.materials.zone\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 09:17:27 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.materials.zone\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 09:17:27 2027 GMT\n  hsts: null\ndomains:\n- domain: materials.zone\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - atlassian\n  - globalsign\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/materials-zone/security/materials-zone-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Materials Informatics
- Materials Science
- Research and Development
- Laboratory Data
- Data Management
- Life Sciences
---
