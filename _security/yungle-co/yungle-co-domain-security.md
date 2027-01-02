---
api_specs:
- filename: yungle-co-account-api-openapi.yml
  format: yaml
  label: Yungle Account API
  slug: yungle-co-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yungle-co/openapi/yungle-co-account-api-openapi.yml
- filename: yungle-co-collections-api-openapi.yml
  format: yaml
  label: Yungle Collections API
  slug: yungle-co-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yungle-co/openapi/yungle-co-collections-api-openapi.yml
- filename: yungle-co-contacts-api-openapi.yml
  format: yaml
  label: Yungle Contacts API
  slug: yungle-co-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yungle-co/openapi/yungle-co-contacts-api-openapi.yml
- filename: yungle-co-downloads-api-openapi.yml
  format: yaml
  label: Yungle Downloads API
  slug: yungle-co-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yungle-co/openapi/yungle-co-downloads-api-openapi.yml
- filename: yungle-co-transfers-api-openapi.yml
  format: yaml
  label: Yungle Transfers API
  slug: yungle-co-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yungle-co/openapi/yungle-co-transfers-api-openapi.yml
- filename: yungle-co-upload-requests-api-openapi.yml
  format: yaml
  label: Yungle Upload requests API
  slug: yungle-co-upload-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yungle-co/openapi/yungle-co-upload-requests-api-openapi.yml
- filename: yungle-co-webhooks-api-openapi.yml
  format: yaml
  label: Yungle Webhooks API
  slug: yungle-co-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yungle-co/openapi/yungle-co-webhooks-api-openapi.yml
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
  domain: yungle.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 09:21:11 2027 GMT
  host: yungle.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  9 17:35:20 2027 GMT
  host: docs.yungle.co
  hsts: true
  hsts_max_age: 63072000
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
name: Yungle Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Yungle, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Yungle
provider_slug: yungle-co
slug: yungle-co-domain-security
source_filename: yungle-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: yungle.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 09:21:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.yungle.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 17:35:20 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: yungle.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/yungle-co/security/yungle-co-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- File Transfer
- End-to-End Encryption
- Sustainability
- Developer Tools
---
