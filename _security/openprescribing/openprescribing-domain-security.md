---
api_specs:
- filename: openprescribing-measures-api-openapi.yml
  format: yaml
  label: OpenPrescribing Measures API
  slug: openprescribing-measures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openprescribing/openapi/openprescribing-measures-api-openapi.yml
- filename: openprescribing-reference-api-openapi.yml
  format: yaml
  label: OpenPrescribing Reference API
  slug: openprescribing-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openprescribing/openapi/openprescribing-reference-api-openapi.yml
- filename: openprescribing-spending-api-openapi.yml
  format: yaml
  label: OpenPrescribing Spending API
  slug: openprescribing-spending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openprescribing/openapi/openprescribing-spending-api-openapi.yml
- filename: openprescribing-tariff-api-openapi.yml
  format: yaml
  label: OpenPrescribing Tariff API
  slug: openprescribing-tariff-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openprescribing/openapi/openprescribing-tariff-api-openapi.yml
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
  domain: openprescribing.net
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 31 18:16:40 2027 GMT
  host: openprescribing.net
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: OpenPrescribing Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenPrescribing, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: OpenPrescribing
provider_slug: openprescribing
slug: openprescribing-domain-security
source_filename: openprescribing-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: openprescribing.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 18:16:40 2027 GMT\n  hsts: null\ndomains:\n- domain: openprescribing.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/openprescribing/security/openprescribing-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Healthcare
- United Kingdom
- NHS
- Prescribing
- Pharmacy
- Open Data
- Primary Care
- Public Health
- Analytics
---
