---
api_specs:
- filename: eatingdisorder-fyi-academy-api-openapi.yml
  format: yaml
  label: Eating Disorder Directory Academy API
  slug: eatingdisorder-fyi-academy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eatingdisorder-fyi/openapi/eatingdisorder-fyi-academy-api-openapi.yml
- filename: eatingdisorder-fyi-admin-api-openapi.yml
  format: yaml
  label: Eating Disorder Directory Admin API
  slug: eatingdisorder-fyi-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eatingdisorder-fyi/openapi/eatingdisorder-fyi-admin-api-openapi.yml
- filename: eatingdisorder-fyi-categories-api-openapi.yml
  format: yaml
  label: Eating Disorder Directory Categories API
  slug: eatingdisorder-fyi-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eatingdisorder-fyi/openapi/eatingdisorder-fyi-categories-api-openapi.yml
- filename: eatingdisorder-fyi-certificates-api-openapi.yml
  format: yaml
  label: Eating Disorder Directory Certificates API
  slug: eatingdisorder-fyi-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eatingdisorder-fyi/openapi/eatingdisorder-fyi-certificates-api-openapi.yml
- filename: eatingdisorder-fyi-listings-api-openapi.yml
  format: yaml
  label: Eating Disorder Directory Listings API
  slug: eatingdisorder-fyi-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eatingdisorder-fyi/openapi/eatingdisorder-fyi-listings-api-openapi.yml
- filename: eatingdisorder-fyi-places-api-openapi.yml
  format: yaml
  label: Eating Disorder Directory Places API
  slug: eatingdisorder-fyi-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eatingdisorder-fyi/openapi/eatingdisorder-fyi-places-api-openapi.yml
- filename: eatingdisorder-fyi-product-categories-api-openapi.yml
  format: yaml
  label: Eating Disorder Directory Product Categories API
  slug: eatingdisorder-fyi-product-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eatingdisorder-fyi/openapi/eatingdisorder-fyi-product-categories-api-openapi.yml
- filename: eatingdisorder-fyi-products-api-openapi.yml
  format: yaml
  label: Eating Disorder Directory Products API
  slug: eatingdisorder-fyi-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eatingdisorder-fyi/openapi/eatingdisorder-fyi-products-api-openapi.yml
- filename: eatingdisorder-fyi-sources-api-openapi.yml
  format: yaml
  label: Eating Disorder Directory Sources API
  slug: eatingdisorder-fyi-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eatingdisorder-fyi/openapi/eatingdisorder-fyi-sources-api-openapi.yml
- filename: eatingdisorder-fyi-sponsor-api-openapi.yml
  format: yaml
  label: Eating Disorder Directory Sponsor API
  slug: eatingdisorder-fyi-sponsor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eatingdisorder-fyi/openapi/eatingdisorder-fyi-sponsor-api-openapi.yml
- filename: eatingdisorder-fyi-stats-api-openapi.yml
  format: yaml
  label: Eating Disorder Directory Stats API
  slug: eatingdisorder-fyi-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eatingdisorder-fyi/openapi/eatingdisorder-fyi-stats-api-openapi.yml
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
  domain: eatingdisorder.fyi
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 19 06:51:50 2027 GMT
  host: eatingdisorder.fyi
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
name: Eating Disorder Directory Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Eating Disorder Directory, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Eating Disorder Directory
provider_slug: eatingdisorder-fyi
slug: eatingdisorder-fyi-domain-security
source_filename: eatingdisorder-fyi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: eatingdisorder.fyi\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 06:51:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: eatingdisorder.fyi\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/eatingdisorder-fyi/security/eatingdisorder-fyi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Health
- Data
- Treatment
---
