---
api_specs:
- filename: relaex-engineers-de-datasheet-api-openapi.yml
  format: yaml
  label: ReLaEx – Engineers Datasheet API
  slug: relaex-engineers-de-datasheet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaex-engineers-de/openapi/relaex-engineers-de-datasheet-api-openapi.yml
- filename: relaex-engineers-de-documents-api-openapi.yml
  format: yaml
  label: ReLaEx – Engineers Documents API
  slug: relaex-engineers-de-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaex-engineers-de/openapi/relaex-engineers-de-documents-api-openapi.yml
- filename: relaex-engineers-de-merchant-api-openapi.yml
  format: yaml
  label: ReLaEx – Engineers Merchant API
  slug: relaex-engineers-de-merchant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaex-engineers-de/openapi/relaex-engineers-de-merchant-api-openapi.yml
- filename: relaex-engineers-de-meta-api-openapi.yml
  format: yaml
  label: ReLaEx – Engineers Meta API
  slug: relaex-engineers-de-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaex-engineers-de/openapi/relaex-engineers-de-meta-api-openapi.yml
- filename: relaex-engineers-de-schema-api-openapi.yml
  format: yaml
  label: ReLaEx – Engineers Schema API
  slug: relaex-engineers-de-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaex-engineers-de/openapi/relaex-engineers-de-schema-api-openapi.yml
- filename: relaex-engineers-de-supplier-api-openapi.yml
  format: yaml
  label: ReLaEx – Engineers Supplier API
  slug: relaex-engineers-de-supplier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaex-engineers-de/openapi/relaex-engineers-de-supplier-api-openapi.yml
- filename: relaex-engineers-de-tables-api-openapi.yml
  format: yaml
  label: ReLaEx – Engineers Tables API
  slug: relaex-engineers-de-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaex-engineers-de/openapi/relaex-engineers-de-tables-api-openapi.yml
- filename: relaex-engineers-de-usage-api-openapi.yml
  format: yaml
  label: ReLaEx – Engineers Usage API
  slug: relaex-engineers-de-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relaex-engineers-de/openapi/relaex-engineers-de-usage-api-openapi.yml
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
  domain: relaex-engineers.de
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 10 11:04:53 2027 GMT
  host: relaex-engineers.de
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 05:42:07 2027 GMT
  host: api.relaex-engineers.de
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ReLaEx – Engineers Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ReLaEx – Engineers, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: ReLaEx – Engineers
provider_slug: relaex-engineers-de
slug: relaex-engineers-de-domain-security
source_filename: relaex-engineers-de-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: relaex-engineers.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 11:04:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.relaex-engineers.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 05:42:07 2027 GMT\n  hsts: null\ndomains:\n- domain: relaex-engineers.de\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/relaex-engineers-de/security/relaex-engineers-de-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Engineering
- PCB
- Design
- Retrofit
- EU
- Company
---
