---
api_specs:
- filename: abatement-fyi-academy-api-openapi.yml
  format: yaml
  label: Abatement Academy API
  slug: abatement-fyi-academy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abatement-fyi/openapi/abatement-fyi-academy-api-openapi.yml
- filename: abatement-fyi-admin-api-openapi.yml
  format: yaml
  label: Abatement Admin API
  slug: abatement-fyi-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abatement-fyi/openapi/abatement-fyi-admin-api-openapi.yml
- filename: abatement-fyi-categories-api-openapi.yml
  format: yaml
  label: Abatement Categories API
  slug: abatement-fyi-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abatement-fyi/openapi/abatement-fyi-categories-api-openapi.yml
- filename: abatement-fyi-certificates-api-openapi.yml
  format: yaml
  label: Abatement Certificates API
  slug: abatement-fyi-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abatement-fyi/openapi/abatement-fyi-certificates-api-openapi.yml
- filename: abatement-fyi-listings-api-openapi.yml
  format: yaml
  label: Abatement Listings API
  slug: abatement-fyi-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abatement-fyi/openapi/abatement-fyi-listings-api-openapi.yml
- filename: abatement-fyi-places-api-openapi.yml
  format: yaml
  label: Abatement Places API
  slug: abatement-fyi-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abatement-fyi/openapi/abatement-fyi-places-api-openapi.yml
- filename: abatement-fyi-product-categories-api-openapi.yml
  format: yaml
  label: Abatement Product Categories API
  slug: abatement-fyi-product-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abatement-fyi/openapi/abatement-fyi-product-categories-api-openapi.yml
- filename: abatement-fyi-products-api-openapi.yml
  format: yaml
  label: Abatement Products API
  slug: abatement-fyi-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abatement-fyi/openapi/abatement-fyi-products-api-openapi.yml
- filename: abatement-fyi-sources-api-openapi.yml
  format: yaml
  label: Abatement Sources API
  slug: abatement-fyi-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abatement-fyi/openapi/abatement-fyi-sources-api-openapi.yml
- filename: abatement-fyi-sponsor-api-openapi.yml
  format: yaml
  label: Abatement Sponsor API
  slug: abatement-fyi-sponsor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abatement-fyi/openapi/abatement-fyi-sponsor-api-openapi.yml
- filename: abatement-fyi-stats-api-openapi.yml
  format: yaml
  label: Abatement Stats API
  slug: abatement-fyi-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abatement-fyi/openapi/abatement-fyi-stats-api-openapi.yml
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
  domain: abatement.fyi
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 03:08:49 2027 GMT
  host: abatement.fyi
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
name: Abatement Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Abatement, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Abatement
provider_slug: abatement-fyi
slug: abatement-fyi-domain-security
source_filename: abatement-fyi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: abatement.fyi\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 03:08:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: abatement.fyi\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/abatement-fyi/security/abatement-fyi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Marketplace
- Asbestos
- Leads
- Contractor
---
