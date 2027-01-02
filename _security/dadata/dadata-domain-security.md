---
api_specs:
- filename: dadata-clean-openapi-generated.yml
  format: yaml
  label: DaData API-методы API
  slug: clean-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dadata/openapi/_ae-authored/dadata-clean-openapi-generated.yml
- filename: dadata-core-openapi-generated.yml
  format: yaml
  label: DaData core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dadata/openapi/_ae-authored/dadata-core-openapi-generated.yml
- filename: dadata-suggest-openapi-generated.yml
  format: yaml
  label: DaData API-методы API
  slug: suggest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dadata/openapi/_ae-authored/dadata-suggest-openapi-generated.yml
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
  domain: dadata.ru
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 29 06:24:11 2027 GMT
  host: dadata.ru
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 29 06:24:11 2027 GMT
  host: suggestions.dadata.ru
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: DaData Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DaData, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: DaData
provider_slug: dadata
slug: dadata-domain-security
source_filename: dadata-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dadata.ru\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 29 06:24:11 2027 GMT\n  hsts: false\n- host: suggestions.dadata.ru\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 29 06:24:11 2027 GMT\n  hsts: false\ndomains:\n- domain: dadata.ru\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dadata/security/dadata-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Data
- Russian
- Data Enrichment
- Address Standardization
---
