---
api_specs:
- filename: sparetech-authentication-api-openapi.yml
  format: yaml
  label: Sparetech Authentication API
  slug: sparetech-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sparetech/openapi/sparetech-authentication-api-openapi.yml
- filename: sparetech-changeintent-api-openapi.yml
  format: yaml
  label: Sparetech ChangeIntent API
  slug: sparetech-changeintent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sparetech/openapi/sparetech-changeintent-api-openapi.yml
- filename: sparetech-creationintent-api-openapi.yml
  format: yaml
  label: Sparetech CreationIntent API
  slug: sparetech-creationintent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sparetech/openapi/sparetech-creationintent-api-openapi.yml
- filename: sparetech-extensionintent-api-openapi.yml
  format: yaml
  label: Sparetech ExtensionIntent API
  slug: sparetech-extensionintent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sparetech/openapi/sparetech-extensionintent-api-openapi.yml
- filename: sparetech-material-master-sync-api-openapi.yml
  format: yaml
  label: Sparetech Material Master Sync API
  slug: sparetech-material-master-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sparetech/openapi/sparetech-material-master-sync-api-openapi.yml
- filename: sparetech-schema-api-openapi.yml
  format: yaml
  label: Sparetech Schema API
  slug: sparetech-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sparetech/openapi/sparetech-schema-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sparetech.io
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - miro
  - notion
  - slack
hosts:
- cert_expires: Feb  7 08:33:10 2027 GMT
  host: www.sparetech.io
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
- cert_expires: Feb  3 16:23:44 2027 GMT
  host: docs.sparetech.io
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
- cert_expires: Jun  3 00:56:46 2027 GMT
  host: sync.sparetech.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sparetech Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sparetech, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Sparetech
provider_slug: sparetech
slug: sparetech-domain-security
source_filename: sparetech-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sparetech.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 08:33:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.sparetech.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 16:23:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: sync.sparetech.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  3 00:56:46 2027 GMT\n  hsts: null\ndomains:\n- domain: sparetech.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - miro\n  - notion\n  - slack\n  mx:\
  \ 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sparetech/security/sparetech-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Manufacturing
- Spare Parts
- MRO
- Maintenance
- Procurement
- Inventory Optimization
- ERP Integration
- SAP
- Master Data Management
---
