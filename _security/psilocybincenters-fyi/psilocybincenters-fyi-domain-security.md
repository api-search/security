---
api_specs:
- filename: psilocybincenters-fyi-academy-api-openapi.yml
  format: yaml
  label: Psilocybin Centers Academy API
  slug: psilocybincenters-fyi-academy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/psilocybincenters-fyi/openapi/psilocybincenters-fyi-academy-api-openapi.yml
- filename: psilocybincenters-fyi-admin-api-openapi.yml
  format: yaml
  label: Psilocybin Centers Admin API
  slug: psilocybincenters-fyi-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/psilocybincenters-fyi/openapi/psilocybincenters-fyi-admin-api-openapi.yml
- filename: psilocybincenters-fyi-categories-api-openapi.yml
  format: yaml
  label: Psilocybin Centers Categories API
  slug: psilocybincenters-fyi-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/psilocybincenters-fyi/openapi/psilocybincenters-fyi-categories-api-openapi.yml
- filename: psilocybincenters-fyi-certificates-api-openapi.yml
  format: yaml
  label: Psilocybin Centers Certificates API
  slug: psilocybincenters-fyi-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/psilocybincenters-fyi/openapi/psilocybincenters-fyi-certificates-api-openapi.yml
- filename: psilocybincenters-fyi-listings-api-openapi.yml
  format: yaml
  label: Psilocybin Centers Listings API
  slug: psilocybincenters-fyi-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/psilocybincenters-fyi/openapi/psilocybincenters-fyi-listings-api-openapi.yml
- filename: psilocybincenters-fyi-places-api-openapi.yml
  format: yaml
  label: Psilocybin Centers Places API
  slug: psilocybincenters-fyi-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/psilocybincenters-fyi/openapi/psilocybincenters-fyi-places-api-openapi.yml
- filename: psilocybincenters-fyi-product-categories-api-openapi.yml
  format: yaml
  label: Psilocybin Centers Product Categories API
  slug: psilocybincenters-fyi-product-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/psilocybincenters-fyi/openapi/psilocybincenters-fyi-product-categories-api-openapi.yml
- filename: psilocybincenters-fyi-products-api-openapi.yml
  format: yaml
  label: Psilocybin Centers Products API
  slug: psilocybincenters-fyi-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/psilocybincenters-fyi/openapi/psilocybincenters-fyi-products-api-openapi.yml
- filename: psilocybincenters-fyi-sources-api-openapi.yml
  format: yaml
  label: Psilocybin Centers Sources API
  slug: psilocybincenters-fyi-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/psilocybincenters-fyi/openapi/psilocybincenters-fyi-sources-api-openapi.yml
- filename: psilocybincenters-fyi-sponsor-api-openapi.yml
  format: yaml
  label: Psilocybin Centers Sponsor API
  slug: psilocybincenters-fyi-sponsor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/psilocybincenters-fyi/openapi/psilocybincenters-fyi-sponsor-api-openapi.yml
- filename: psilocybincenters-fyi-stats-api-openapi.yml
  format: yaml
  label: Psilocybin Centers Stats API
  slug: psilocybincenters-fyi-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/psilocybincenters-fyi/openapi/psilocybincenters-fyi-stats-api-openapi.yml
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
  domain: psilocybincenters.fyi
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 19 06:44:42 2027 GMT
  host: psilocybincenters.fyi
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
name: Psilocybin Centers Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Psilocybin Centers, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Psilocybin Centers
provider_slug: psilocybincenters-fyi
slug: psilocybincenters-fyi-domain-security
source_filename: psilocybincenters-fyi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: psilocybincenters.fyi\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 06:44:42 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: psilocybincenters.fyi\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/psilocybincenters-fyi/security/psilocybincenters-fyi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Directory
- psilocybin centers
- Natural Medicine
- state program guides
- license records
---
