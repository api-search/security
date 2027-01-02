---
api_specs:
- filename: plumberpros-fyi-academy-api-openapi.yml
  format: yaml
  label: Plumber Pros Academy API
  slug: plumberpros-fyi-academy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plumberpros-fyi/openapi/plumberpros-fyi-academy-api-openapi.yml
- filename: plumberpros-fyi-admin-api-openapi.yml
  format: yaml
  label: Plumber Pros Admin API
  slug: plumberpros-fyi-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plumberpros-fyi/openapi/plumberpros-fyi-admin-api-openapi.yml
- filename: plumberpros-fyi-categories-api-openapi.yml
  format: yaml
  label: Plumber Pros Categories API
  slug: plumberpros-fyi-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plumberpros-fyi/openapi/plumberpros-fyi-categories-api-openapi.yml
- filename: plumberpros-fyi-certificates-api-openapi.yml
  format: yaml
  label: Plumber Pros Certificates API
  slug: plumberpros-fyi-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plumberpros-fyi/openapi/plumberpros-fyi-certificates-api-openapi.yml
- filename: plumberpros-fyi-listings-api-openapi.yml
  format: yaml
  label: Plumber Pros Listings API
  slug: plumberpros-fyi-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plumberpros-fyi/openapi/plumberpros-fyi-listings-api-openapi.yml
- filename: plumberpros-fyi-places-api-openapi.yml
  format: yaml
  label: Plumber Pros Places API
  slug: plumberpros-fyi-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plumberpros-fyi/openapi/plumberpros-fyi-places-api-openapi.yml
- filename: plumberpros-fyi-product-categories-api-openapi.yml
  format: yaml
  label: Plumber Pros Product Categories API
  slug: plumberpros-fyi-product-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plumberpros-fyi/openapi/plumberpros-fyi-product-categories-api-openapi.yml
- filename: plumberpros-fyi-products-api-openapi.yml
  format: yaml
  label: Plumber Pros Products API
  slug: plumberpros-fyi-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plumberpros-fyi/openapi/plumberpros-fyi-products-api-openapi.yml
- filename: plumberpros-fyi-sources-api-openapi.yml
  format: yaml
  label: Plumber Pros Sources API
  slug: plumberpros-fyi-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plumberpros-fyi/openapi/plumberpros-fyi-sources-api-openapi.yml
- filename: plumberpros-fyi-sponsor-api-openapi.yml
  format: yaml
  label: Plumber Pros Sponsor API
  slug: plumberpros-fyi-sponsor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plumberpros-fyi/openapi/plumberpros-fyi-sponsor-api-openapi.yml
- filename: plumberpros-fyi-stats-api-openapi.yml
  format: yaml
  label: Plumber Pros Stats API
  slug: plumberpros-fyi-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plumberpros-fyi/openapi/plumberpros-fyi-stats-api-openapi.yml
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
  domain: plumberpros.fyi
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 01:18:29 2027 GMT
  host: plumberpros.fyi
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
name: Plumber Pros Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Plumber Pros, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Plumber Pros
provider_slug: plumberpros-fyi
slug: plumberpros-fyi-domain-security
source_filename: plumberpros-fyi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: plumberpros.fyi\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 01:18:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: plumberpros.fyi\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/plumberpros-fyi/security/plumberpros-fyi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Plumbing
- Marketplace
- Directory
- Home Services
---
