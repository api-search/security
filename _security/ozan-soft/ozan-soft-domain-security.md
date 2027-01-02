---
api_specs:
- filename: ozan-soft-gender-inference-api-openapi.yml
  format: yaml
  label: Ozan Soft Gender inference API
  slug: ozan-soft-gender-inference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozan-soft/openapi/ozan-soft-gender-inference-api-openapi.yml
- filename: ozan-soft-phone-api-openapi.yml
  format: yaml
  label: Ozan Soft Phone API
  slug: ozan-soft-phone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozan-soft/openapi/ozan-soft-phone-api-openapi.yml
- filename: ozan-soft-quota-api-openapi.yml
  format: yaml
  label: Ozan Soft Quota API
  slug: ozan-soft-quota-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozan-soft/openapi/ozan-soft-quota-api-openapi.yml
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
  domain: genderapi.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 15 04:27:56 2027 GMT
  host: www.genderapi.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 17 06:12:38 2027 GMT
  host: api.genderapi.io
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
name: Ozan Soft Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ozan Soft, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Ozan Soft
provider_slug: ozan-soft
slug: ozan-soft-domain-security
source_filename: ozan-soft-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.genderapi.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 04:27:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.genderapi.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 06:12:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: genderapi.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ozan-soft/security/ozan-soft-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Data Enrichment
- Gender Detection
- Name Analysis
- Demographics
- Identity
- Marketing Data
- Developer API
- Phone Validation
---
