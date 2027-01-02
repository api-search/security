---
api_specs:
- filename: doulas-fyi-academy-api-openapi.yml
  format: yaml
  label: Doulas Academy API
  slug: doulas-fyi-academy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doulas-fyi/openapi/doulas-fyi-academy-api-openapi.yml
- filename: doulas-fyi-admin-api-openapi.yml
  format: yaml
  label: Doulas Admin API
  slug: doulas-fyi-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doulas-fyi/openapi/doulas-fyi-admin-api-openapi.yml
- filename: doulas-fyi-categories-api-openapi.yml
  format: yaml
  label: Doulas Categories API
  slug: doulas-fyi-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doulas-fyi/openapi/doulas-fyi-categories-api-openapi.yml
- filename: doulas-fyi-certificates-api-openapi.yml
  format: yaml
  label: Doulas Certificates API
  slug: doulas-fyi-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doulas-fyi/openapi/doulas-fyi-certificates-api-openapi.yml
- filename: doulas-fyi-listings-api-openapi.yml
  format: yaml
  label: Doulas Listings API
  slug: doulas-fyi-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doulas-fyi/openapi/doulas-fyi-listings-api-openapi.yml
- filename: doulas-fyi-places-api-openapi.yml
  format: yaml
  label: Doulas Places API
  slug: doulas-fyi-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doulas-fyi/openapi/doulas-fyi-places-api-openapi.yml
- filename: doulas-fyi-product-categories-api-openapi.yml
  format: yaml
  label: Doulas Product Categories API
  slug: doulas-fyi-product-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doulas-fyi/openapi/doulas-fyi-product-categories-api-openapi.yml
- filename: doulas-fyi-products-api-openapi.yml
  format: yaml
  label: Doulas Products API
  slug: doulas-fyi-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doulas-fyi/openapi/doulas-fyi-products-api-openapi.yml
- filename: doulas-fyi-sources-api-openapi.yml
  format: yaml
  label: Doulas Sources API
  slug: doulas-fyi-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doulas-fyi/openapi/doulas-fyi-sources-api-openapi.yml
- filename: doulas-fyi-sponsor-api-openapi.yml
  format: yaml
  label: Doulas Sponsor API
  slug: doulas-fyi-sponsor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doulas-fyi/openapi/doulas-fyi-sponsor-api-openapi.yml
- filename: doulas-fyi-stats-api-openapi.yml
  format: yaml
  label: Doulas Stats API
  slug: doulas-fyi-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doulas-fyi/openapi/doulas-fyi-stats-api-openapi.yml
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
  domain: doulas.fyi
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 19 06:48:49 2027 GMT
  host: doulas.fyi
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
name: Doulas Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Doulas, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Doulas
provider_slug: doulas-fyi
slug: doulas-fyi-domain-security
source_filename: doulas-fyi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: doulas.fyi\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 06:48:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: doulas.fyi\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/doulas-fyi/security/doulas-fyi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Directory
- Doula
- Healthcare
---
