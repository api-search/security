---
api_specs:
- filename: peptideclinic-fyi-academy-api-openapi.yml
  format: yaml
  label: PeptideClinic Academy API
  slug: peptideclinic-fyi-academy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peptideclinic-fyi/openapi/peptideclinic-fyi-academy-api-openapi.yml
- filename: peptideclinic-fyi-admin-api-openapi.yml
  format: yaml
  label: PeptideClinic Admin API
  slug: peptideclinic-fyi-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peptideclinic-fyi/openapi/peptideclinic-fyi-admin-api-openapi.yml
- filename: peptideclinic-fyi-categories-api-openapi.yml
  format: yaml
  label: PeptideClinic Categories API
  slug: peptideclinic-fyi-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peptideclinic-fyi/openapi/peptideclinic-fyi-categories-api-openapi.yml
- filename: peptideclinic-fyi-certificates-api-openapi.yml
  format: yaml
  label: PeptideClinic Certificates API
  slug: peptideclinic-fyi-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peptideclinic-fyi/openapi/peptideclinic-fyi-certificates-api-openapi.yml
- filename: peptideclinic-fyi-listings-api-openapi.yml
  format: yaml
  label: PeptideClinic Listings API
  slug: peptideclinic-fyi-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peptideclinic-fyi/openapi/peptideclinic-fyi-listings-api-openapi.yml
- filename: peptideclinic-fyi-places-api-openapi.yml
  format: yaml
  label: PeptideClinic Places API
  slug: peptideclinic-fyi-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peptideclinic-fyi/openapi/peptideclinic-fyi-places-api-openapi.yml
- filename: peptideclinic-fyi-product-categories-api-openapi.yml
  format: yaml
  label: PeptideClinic Product Categories API
  slug: peptideclinic-fyi-product-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peptideclinic-fyi/openapi/peptideclinic-fyi-product-categories-api-openapi.yml
- filename: peptideclinic-fyi-products-api-openapi.yml
  format: yaml
  label: PeptideClinic Products API
  slug: peptideclinic-fyi-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peptideclinic-fyi/openapi/peptideclinic-fyi-products-api-openapi.yml
- filename: peptideclinic-fyi-sources-api-openapi.yml
  format: yaml
  label: PeptideClinic Sources API
  slug: peptideclinic-fyi-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peptideclinic-fyi/openapi/peptideclinic-fyi-sources-api-openapi.yml
- filename: peptideclinic-fyi-sponsor-api-openapi.yml
  format: yaml
  label: PeptideClinic Sponsor API
  slug: peptideclinic-fyi-sponsor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peptideclinic-fyi/openapi/peptideclinic-fyi-sponsor-api-openapi.yml
- filename: peptideclinic-fyi-stats-api-openapi.yml
  format: yaml
  label: PeptideClinic Stats API
  slug: peptideclinic-fyi-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peptideclinic-fyi/openapi/peptideclinic-fyi-stats-api-openapi.yml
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
  domain: peptideclinic.fyi
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 19 06:50:04 2027 GMT
  host: peptideclinic.fyi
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
name: PeptideClinic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PeptideClinic, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: PeptideClinic
provider_slug: peptideclinic-fyi
slug: peptideclinic-fyi-domain-security
source_filename: peptideclinic-fyi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: peptideclinic.fyi\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 06:50:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: peptideclinic.fyi\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/peptideclinic-fyi/security/peptideclinic-fyi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Directory
- Healthcare
- Peptide Therapy
- US
---
