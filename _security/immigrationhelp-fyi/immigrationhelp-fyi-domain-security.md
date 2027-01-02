---
api_specs:
- filename: immigrationhelp-fyi-academy-api-openapi.yml
  format: yaml
  label: ImmigrationHelp Academy API
  slug: immigrationhelp-fyi-academy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immigrationhelp-fyi/openapi/immigrationhelp-fyi-academy-api-openapi.yml
- filename: immigrationhelp-fyi-admin-api-openapi.yml
  format: yaml
  label: ImmigrationHelp Admin API
  slug: immigrationhelp-fyi-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immigrationhelp-fyi/openapi/immigrationhelp-fyi-admin-api-openapi.yml
- filename: immigrationhelp-fyi-categories-api-openapi.yml
  format: yaml
  label: ImmigrationHelp Categories API
  slug: immigrationhelp-fyi-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immigrationhelp-fyi/openapi/immigrationhelp-fyi-categories-api-openapi.yml
- filename: immigrationhelp-fyi-certificates-api-openapi.yml
  format: yaml
  label: ImmigrationHelp Certificates API
  slug: immigrationhelp-fyi-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immigrationhelp-fyi/openapi/immigrationhelp-fyi-certificates-api-openapi.yml
- filename: immigrationhelp-fyi-listings-api-openapi.yml
  format: yaml
  label: ImmigrationHelp Listings API
  slug: immigrationhelp-fyi-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immigrationhelp-fyi/openapi/immigrationhelp-fyi-listings-api-openapi.yml
- filename: immigrationhelp-fyi-places-api-openapi.yml
  format: yaml
  label: ImmigrationHelp Places API
  slug: immigrationhelp-fyi-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immigrationhelp-fyi/openapi/immigrationhelp-fyi-places-api-openapi.yml
- filename: immigrationhelp-fyi-product-categories-api-openapi.yml
  format: yaml
  label: ImmigrationHelp Product Categories API
  slug: immigrationhelp-fyi-product-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immigrationhelp-fyi/openapi/immigrationhelp-fyi-product-categories-api-openapi.yml
- filename: immigrationhelp-fyi-products-api-openapi.yml
  format: yaml
  label: ImmigrationHelp Products API
  slug: immigrationhelp-fyi-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immigrationhelp-fyi/openapi/immigrationhelp-fyi-products-api-openapi.yml
- filename: immigrationhelp-fyi-sources-api-openapi.yml
  format: yaml
  label: ImmigrationHelp Sources API
  slug: immigrationhelp-fyi-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immigrationhelp-fyi/openapi/immigrationhelp-fyi-sources-api-openapi.yml
- filename: immigrationhelp-fyi-sponsor-api-openapi.yml
  format: yaml
  label: ImmigrationHelp Sponsor API
  slug: immigrationhelp-fyi-sponsor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immigrationhelp-fyi/openapi/immigrationhelp-fyi-sponsor-api-openapi.yml
- filename: immigrationhelp-fyi-stats-api-openapi.yml
  format: yaml
  label: ImmigrationHelp Stats API
  slug: immigrationhelp-fyi-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/immigrationhelp-fyi/openapi/immigrationhelp-fyi-stats-api-openapi.yml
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
  domain: immigrationhelp.fyi
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 19 06:48:42 2027 GMT
  host: immigrationhelp.fyi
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
name: ImmigrationHelp Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ImmigrationHelp, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ImmigrationHelp
provider_slug: immigrationhelp-fyi
slug: immigrationhelp-fyi-domain-security
source_filename: immigrationhelp-fyi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: immigrationhelp.fyi\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 06:48:42 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: immigrationhelp.fyi\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/immigrationhelp-fyi/security/immigrationhelp-fyi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Immigration
- Legal
- Directory
---
