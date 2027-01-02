---
api_specs:
- filename: sleepstudies-fyi-academy-api-openapi.yml
  format: yaml
  label: SleepStudies Academy API
  slug: sleepstudies-fyi-academy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sleepstudies-fyi/openapi/sleepstudies-fyi-academy-api-openapi.yml
- filename: sleepstudies-fyi-admin-api-openapi.yml
  format: yaml
  label: SleepStudies Admin API
  slug: sleepstudies-fyi-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sleepstudies-fyi/openapi/sleepstudies-fyi-admin-api-openapi.yml
- filename: sleepstudies-fyi-categories-api-openapi.yml
  format: yaml
  label: SleepStudies Categories API
  slug: sleepstudies-fyi-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sleepstudies-fyi/openapi/sleepstudies-fyi-categories-api-openapi.yml
- filename: sleepstudies-fyi-certificates-api-openapi.yml
  format: yaml
  label: SleepStudies Certificates API
  slug: sleepstudies-fyi-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sleepstudies-fyi/openapi/sleepstudies-fyi-certificates-api-openapi.yml
- filename: sleepstudies-fyi-listings-api-openapi.yml
  format: yaml
  label: SleepStudies Listings API
  slug: sleepstudies-fyi-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sleepstudies-fyi/openapi/sleepstudies-fyi-listings-api-openapi.yml
- filename: sleepstudies-fyi-places-api-openapi.yml
  format: yaml
  label: SleepStudies Places API
  slug: sleepstudies-fyi-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sleepstudies-fyi/openapi/sleepstudies-fyi-places-api-openapi.yml
- filename: sleepstudies-fyi-product-categories-api-openapi.yml
  format: yaml
  label: SleepStudies Product Categories API
  slug: sleepstudies-fyi-product-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sleepstudies-fyi/openapi/sleepstudies-fyi-product-categories-api-openapi.yml
- filename: sleepstudies-fyi-products-api-openapi.yml
  format: yaml
  label: SleepStudies Products API
  slug: sleepstudies-fyi-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sleepstudies-fyi/openapi/sleepstudies-fyi-products-api-openapi.yml
- filename: sleepstudies-fyi-sources-api-openapi.yml
  format: yaml
  label: SleepStudies Sources API
  slug: sleepstudies-fyi-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sleepstudies-fyi/openapi/sleepstudies-fyi-sources-api-openapi.yml
- filename: sleepstudies-fyi-sponsor-api-openapi.yml
  format: yaml
  label: SleepStudies Sponsor API
  slug: sleepstudies-fyi-sponsor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sleepstudies-fyi/openapi/sleepstudies-fyi-sponsor-api-openapi.yml
- filename: sleepstudies-fyi-stats-api-openapi.yml
  format: yaml
  label: SleepStudies Stats API
  slug: sleepstudies-fyi-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sleepstudies-fyi/openapi/sleepstudies-fyi-stats-api-openapi.yml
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
  domain: sleepstudies.fyi
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 27 02:31:32 2027 GMT
  host: sleepstudies.fyi
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SleepStudies Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SleepStudies, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SleepStudies
provider_slug: sleepstudies-fyi
slug: sleepstudies-fyi-domain-security
source_filename: sleepstudies-fyi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sleepstudies.fyi\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 02:31:32 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: sleepstudies.fyi\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sleepstudies-fyi/security/sleepstudies-fyi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Sleep
- Health
- Directory
- Clinics
- Healthcare
---
