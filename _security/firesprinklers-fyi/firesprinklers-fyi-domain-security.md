---
api_specs:
- filename: firesprinklers-fyi-academy-api-openapi.yml
  format: yaml
  label: Fire Sprinklers Academy API
  slug: firesprinklers-fyi-academy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firesprinklers-fyi/openapi/firesprinklers-fyi-academy-api-openapi.yml
- filename: firesprinklers-fyi-admin-api-openapi.yml
  format: yaml
  label: Fire Sprinklers Admin API
  slug: firesprinklers-fyi-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firesprinklers-fyi/openapi/firesprinklers-fyi-admin-api-openapi.yml
- filename: firesprinklers-fyi-categories-api-openapi.yml
  format: yaml
  label: Fire Sprinklers Categories API
  slug: firesprinklers-fyi-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firesprinklers-fyi/openapi/firesprinklers-fyi-categories-api-openapi.yml
- filename: firesprinklers-fyi-certificates-api-openapi.yml
  format: yaml
  label: Fire Sprinklers Certificates API
  slug: firesprinklers-fyi-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firesprinklers-fyi/openapi/firesprinklers-fyi-certificates-api-openapi.yml
- filename: firesprinklers-fyi-listings-api-openapi.yml
  format: yaml
  label: Fire Sprinklers Listings API
  slug: firesprinklers-fyi-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firesprinklers-fyi/openapi/firesprinklers-fyi-listings-api-openapi.yml
- filename: firesprinklers-fyi-places-api-openapi.yml
  format: yaml
  label: Fire Sprinklers Places API
  slug: firesprinklers-fyi-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firesprinklers-fyi/openapi/firesprinklers-fyi-places-api-openapi.yml
- filename: firesprinklers-fyi-product-categories-api-openapi.yml
  format: yaml
  label: Fire Sprinklers Product Categories API
  slug: firesprinklers-fyi-product-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firesprinklers-fyi/openapi/firesprinklers-fyi-product-categories-api-openapi.yml
- filename: firesprinklers-fyi-products-api-openapi.yml
  format: yaml
  label: Fire Sprinklers Products API
  slug: firesprinklers-fyi-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firesprinklers-fyi/openapi/firesprinklers-fyi-products-api-openapi.yml
- filename: firesprinklers-fyi-sources-api-openapi.yml
  format: yaml
  label: Fire Sprinklers Sources API
  slug: firesprinklers-fyi-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firesprinklers-fyi/openapi/firesprinklers-fyi-sources-api-openapi.yml
- filename: firesprinklers-fyi-sponsor-api-openapi.yml
  format: yaml
  label: Fire Sprinklers Sponsor API
  slug: firesprinklers-fyi-sponsor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firesprinklers-fyi/openapi/firesprinklers-fyi-sponsor-api-openapi.yml
- filename: firesprinklers-fyi-stats-api-openapi.yml
  format: yaml
  label: Fire Sprinklers Stats API
  slug: firesprinklers-fyi-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/firesprinklers-fyi/openapi/firesprinklers-fyi-stats-api-openapi.yml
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
  domain: firesprinklers.fyi
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 23:45:49 2027 GMT
  host: firesprinklers.fyi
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
name: Fire Sprinklers Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fire Sprinklers, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Fire Sprinklers
provider_slug: firesprinklers-fyi
slug: firesprinklers-fyi-domain-security
source_filename: firesprinklers-fyi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: firesprinklers.fyi\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 23:45:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: firesprinklers.fyi\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/firesprinklers-fyi/security/firesprinklers-fyi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fire Sprinklers
- Directory
- Contractors
- Fire Safety
- USA
- Canada
---
