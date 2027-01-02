---
api_specs:
- filename: finevoice-openapi-generated.yml
  format: yaml
  label: FineVoice (Fineshare) API
  slug: finevoice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finevoice/openapi/_ae-authored/finevoice-openapi-generated.yml
- filename: finevoice-openapi-openapi.json
  format: json
  label: FineVoice (Fineshare) Openapi API
  slug: finevoice-fineshare-openapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finevoice/openapi/_original/finevoice-openapi-openapi.json
- filename: finevoice-changeaudiofile-openapi.json
  format: json
  label: FineVoice (Fineshare) Changeaudiofile API
  slug: finevoice-fineshare-changeaudiofile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finevoice/openapi/_original/finevoice-changeaudiofile-openapi.json
- filename: finevoice-listmodels-openapi.json
  format: json
  label: FineVoice (Fineshare) Listmodels API
  slug: finevoice-fineshare-listmodels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finevoice/openapi/_original/finevoice-listmodels-openapi.json
- filename: finevoice-pagevoices-openapi.json
  format: json
  label: FineVoice (Fineshare) Pagevoices API
  slug: finevoice-fineshare-pagevoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finevoice/openapi/_original/finevoice-pagevoices-openapi.json
- filename: finevoice-getvoicedetail-openapi.json
  format: json
  label: FineVoice (Fineshare) Getvoicedetail API
  slug: finevoice-fineshare-getvoicedetail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finevoice/openapi/_original/finevoice-getvoicedetail-openapi.json
- filename: finevoice-uploadaudiofile-openapi.json
  format: json
  label: FineVoice (Fineshare) Uploadaudiofile API
  slug: finevoice-fineshare-uploadaudiofile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finevoice/openapi/_original/finevoice-uploadaudiofile-openapi.json
- filename: finevoice-createaudiofilechanger-openapi.json
  format: json
  label: FineVoice (Fineshare) Createaudiofilechanger API
  slug: finevoice-fineshare-createaudiofilechanger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finevoice/openapi/_original/finevoice-createaudiofilechanger-openapi.json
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
  domain: finevoice.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  2 12:44:09 2027 GMT
  host: finevoice.ai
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
- cert_expires: Jan 28 09:41:47 2027 GMT
  host: api.finevoice.ai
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
- cert_expires: Feb 26 23:59:59 2027 GMT
  host: apis.finevoice.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: FineVoice (Fineshare) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FineVoice (Fineshare), probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: FineVoice (Fineshare)
provider_slug: finevoice
slug: finevoice-domain-security
source_filename: finevoice-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: finevoice.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 12:44:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.finevoice.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 09:41:47 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: apis.finevoice.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: finevoice.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/finevoice/security/finevoice-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Voice
- Text-to-Speech
- Audio
---
