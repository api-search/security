---
api_specs:
- filename: awen-billing-api-openapi.yml
  format: yaml
  label: Awen Billing API
  slug: awen-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awen/openapi/awen-billing-api-openapi.yml
- filename: awen-create-api-openapi.yml
  format: yaml
  label: Awen Create API
  slug: awen-create-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awen/openapi/awen-create-api-openapi.yml
- filename: awen-key-api-openapi.yml
  format: yaml
  label: Awen Key API
  slug: awen-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awen/openapi/awen-key-api-openapi.yml
- filename: awen-organise-api-openapi.yml
  format: yaml
  label: Awen Organise API
  slug: awen-organise-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awen/openapi/awen-organise-api-openapi.yml
- filename: awen-read-api-openapi.yml
  format: yaml
  label: Awen Read API
  slug: awen-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awen/openapi/awen-read-api-openapi.yml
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
  domain: awen.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  4 03:29:54 2027 GMT
  host: www.awen.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  9 22:47:54 2027 GMT
  host: app.awen.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Awen Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Awen, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Awen
provider_slug: awen
slug: awen-domain-security
source_filename: awen-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.awen.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 03:29:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.awen.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 22:47:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: awen.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/awen/security/awen-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Visual Creation
- Creative Tools
- Software-as-a-Service
- Y Combinator
---
