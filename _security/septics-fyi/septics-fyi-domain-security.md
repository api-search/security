---
api_specs:
- filename: septics-fyi-academy-api-openapi.yml
  format: yaml
  label: Septics Academy API
  slug: septics-fyi-academy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/septics-fyi/openapi/septics-fyi-academy-api-openapi.yml
- filename: septics-fyi-admin-api-openapi.yml
  format: yaml
  label: Septics Admin API
  slug: septics-fyi-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/septics-fyi/openapi/septics-fyi-admin-api-openapi.yml
- filename: septics-fyi-categories-api-openapi.yml
  format: yaml
  label: Septics Categories API
  slug: septics-fyi-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/septics-fyi/openapi/septics-fyi-categories-api-openapi.yml
- filename: septics-fyi-certificates-api-openapi.yml
  format: yaml
  label: Septics Certificates API
  slug: septics-fyi-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/septics-fyi/openapi/septics-fyi-certificates-api-openapi.yml
- filename: septics-fyi-listings-api-openapi.yml
  format: yaml
  label: Septics Listings API
  slug: septics-fyi-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/septics-fyi/openapi/septics-fyi-listings-api-openapi.yml
- filename: septics-fyi-places-api-openapi.yml
  format: yaml
  label: Septics Places API
  slug: septics-fyi-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/septics-fyi/openapi/septics-fyi-places-api-openapi.yml
- filename: septics-fyi-product-categories-api-openapi.yml
  format: yaml
  label: Septics Product Categories API
  slug: septics-fyi-product-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/septics-fyi/openapi/septics-fyi-product-categories-api-openapi.yml
- filename: septics-fyi-products-api-openapi.yml
  format: yaml
  label: Septics Products API
  slug: septics-fyi-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/septics-fyi/openapi/septics-fyi-products-api-openapi.yml
- filename: septics-fyi-sources-api-openapi.yml
  format: yaml
  label: Septics Sources API
  slug: septics-fyi-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/septics-fyi/openapi/septics-fyi-sources-api-openapi.yml
- filename: septics-fyi-sponsor-api-openapi.yml
  format: yaml
  label: Septics Sponsor API
  slug: septics-fyi-sponsor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/septics-fyi/openapi/septics-fyi-sponsor-api-openapi.yml
- filename: septics-fyi-stats-api-openapi.yml
  format: yaml
  label: Septics Stats API
  slug: septics-fyi-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/septics-fyi/openapi/septics-fyi-stats-api-openapi.yml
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
  domain: septics.fyi
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 23:25:11 2027 GMT
  host: septics.fyi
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
name: Septics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Septics, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Septics
provider_slug: septics-fyi
slug: septics-fyi-domain-security
source_filename: septics-fyi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: septics.fyi\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 23:25:11 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: septics.fyi\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/septics-fyi/security/septics-fyi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Septic Installation
- Septic Inspection
- Septic Pumping
- Septic Repair
- Aerobic System Maintenance
- Onsite Wastewater
---
