---
api_specs:
- filename: dishdirectory-com-academy-api-openapi.yml
  format: yaml
  label: Dish Directory Academy API
  slug: dishdirectory-com-academy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dishdirectory-com/openapi/dishdirectory-com-academy-api-openapi.yml
- filename: dishdirectory-com-admin-api-openapi.yml
  format: yaml
  label: Dish Directory Admin API
  slug: dishdirectory-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dishdirectory-com/openapi/dishdirectory-com-admin-api-openapi.yml
- filename: dishdirectory-com-categories-api-openapi.yml
  format: yaml
  label: Dish Directory Categories API
  slug: dishdirectory-com-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dishdirectory-com/openapi/dishdirectory-com-categories-api-openapi.yml
- filename: dishdirectory-com-certificates-api-openapi.yml
  format: yaml
  label: Dish Directory Certificates API
  slug: dishdirectory-com-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dishdirectory-com/openapi/dishdirectory-com-certificates-api-openapi.yml
- filename: dishdirectory-com-listings-api-openapi.yml
  format: yaml
  label: Dish Directory Listings API
  slug: dishdirectory-com-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dishdirectory-com/openapi/dishdirectory-com-listings-api-openapi.yml
- filename: dishdirectory-com-places-api-openapi.yml
  format: yaml
  label: Dish Directory Places API
  slug: dishdirectory-com-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dishdirectory-com/openapi/dishdirectory-com-places-api-openapi.yml
- filename: dishdirectory-com-product-categories-api-openapi.yml
  format: yaml
  label: Dish Directory Product Categories API
  slug: dishdirectory-com-product-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dishdirectory-com/openapi/dishdirectory-com-product-categories-api-openapi.yml
- filename: dishdirectory-com-products-api-openapi.yml
  format: yaml
  label: Dish Directory Products API
  slug: dishdirectory-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dishdirectory-com/openapi/dishdirectory-com-products-api-openapi.yml
- filename: dishdirectory-com-sources-api-openapi.yml
  format: yaml
  label: Dish Directory Sources API
  slug: dishdirectory-com-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dishdirectory-com/openapi/dishdirectory-com-sources-api-openapi.yml
- filename: dishdirectory-com-stats-api-openapi.yml
  format: yaml
  label: Dish Directory Stats API
  slug: dishdirectory-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dishdirectory-com/openapi/dishdirectory-com-stats-api-openapi.yml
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
  domain: dishdirectory.com
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  7 22:13:47 2027 GMT
  host: dishdirectory.com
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
name: Dish Directory Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dish Directory, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Dish Directory
provider_slug: dishdirectory-com
slug: dishdirectory-com-domain-security
source_filename: dishdirectory-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dishdirectory.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 22:13:47 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: dishdirectory.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dishdirectory-com/security/dishdirectory-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Restaurant
- Food
- Data
- Listings
- Discovery
---
