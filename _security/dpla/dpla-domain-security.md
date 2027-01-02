---
api_specs:
- filename: dpla-authentication-api-openapi.yml
  format: yaml
  label: Digital Public Library of America Authentication API
  slug: dpla-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dpla/openapi/dpla-authentication-api-openapi.yml
- filename: dpla-items-api-openapi.yml
  format: yaml
  label: Digital Public Library of America Items API
  slug: dpla-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dpla/openapi/dpla-items-api-openapi.yml
- filename: dpla-primary-source-sets-api-openapi.yml
  format: yaml
  label: Digital Public Library of America Primary Source Sets API
  slug: dpla-primary-source-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dpla/openapi/dpla-primary-source-sets-api-openapi.yml
- filename: dpla-utilities-api-openapi.yml
  format: yaml
  label: Digital Public Library of America Utilities API
  slug: dpla-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dpla/openapi/dpla-utilities-api-openapi.yml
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
  domain: dp.la
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Apr 13 23:59:59 2027 GMT
  host: dp.la
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr 13 23:59:59 2027 GMT
  host: pro.dp.la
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
- cert_expires: Apr 13 23:59:59 2027 GMT
  host: api.dp.la
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Digital Public Library of America Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Digital Public Library of America, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Digital Public Library of America
provider_slug: dpla
slug: dpla-domain-security
source_filename: dpla-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dp.la\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 13 23:59:59 2027 GMT\n  hsts: null\n- host: pro.dp.la\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 13 23:59:59 2027 GMT\n  hsts: null\n- host: api.dp.la\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 13 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: dp.la\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dpla/security/dpla-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Cultural Heritage
- Library
- Archives
- Museums
- Open Data
- Metadata
- Digital Collections
- Public Domain
---
