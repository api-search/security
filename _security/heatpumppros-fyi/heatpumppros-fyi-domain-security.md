---
api_specs:
- filename: heatpumppros-fyi-academy-api-openapi.yml
  format: yaml
  label: Heat Pump Pros Academy API
  slug: heatpumppros-fyi-academy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heatpumppros-fyi/openapi/heatpumppros-fyi-academy-api-openapi.yml
- filename: heatpumppros-fyi-admin-api-openapi.yml
  format: yaml
  label: Heat Pump Pros Admin API
  slug: heatpumppros-fyi-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heatpumppros-fyi/openapi/heatpumppros-fyi-admin-api-openapi.yml
- filename: heatpumppros-fyi-categories-api-openapi.yml
  format: yaml
  label: Heat Pump Pros Categories API
  slug: heatpumppros-fyi-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heatpumppros-fyi/openapi/heatpumppros-fyi-categories-api-openapi.yml
- filename: heatpumppros-fyi-certificates-api-openapi.yml
  format: yaml
  label: Heat Pump Pros Certificates API
  slug: heatpumppros-fyi-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heatpumppros-fyi/openapi/heatpumppros-fyi-certificates-api-openapi.yml
- filename: heatpumppros-fyi-listings-api-openapi.yml
  format: yaml
  label: Heat Pump Pros Listings API
  slug: heatpumppros-fyi-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heatpumppros-fyi/openapi/heatpumppros-fyi-listings-api-openapi.yml
- filename: heatpumppros-fyi-places-api-openapi.yml
  format: yaml
  label: Heat Pump Pros Places API
  slug: heatpumppros-fyi-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heatpumppros-fyi/openapi/heatpumppros-fyi-places-api-openapi.yml
- filename: heatpumppros-fyi-product-categories-api-openapi.yml
  format: yaml
  label: Heat Pump Pros Product Categories API
  slug: heatpumppros-fyi-product-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heatpumppros-fyi/openapi/heatpumppros-fyi-product-categories-api-openapi.yml
- filename: heatpumppros-fyi-products-api-openapi.yml
  format: yaml
  label: Heat Pump Pros Products API
  slug: heatpumppros-fyi-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heatpumppros-fyi/openapi/heatpumppros-fyi-products-api-openapi.yml
- filename: heatpumppros-fyi-sources-api-openapi.yml
  format: yaml
  label: Heat Pump Pros Sources API
  slug: heatpumppros-fyi-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heatpumppros-fyi/openapi/heatpumppros-fyi-sources-api-openapi.yml
- filename: heatpumppros-fyi-sponsor-api-openapi.yml
  format: yaml
  label: Heat Pump Pros Sponsor API
  slug: heatpumppros-fyi-sponsor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heatpumppros-fyi/openapi/heatpumppros-fyi-sponsor-api-openapi.yml
- filename: heatpumppros-fyi-stats-api-openapi.yml
  format: yaml
  label: Heat Pump Pros Stats API
  slug: heatpumppros-fyi-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heatpumppros-fyi/openapi/heatpumppros-fyi-stats-api-openapi.yml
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
  domain: heatpumppros.fyi
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 03:43:44 2027 GMT
  host: heatpumppros.fyi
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
name: Heat Pump Pros Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Heat Pump Pros, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Heat Pump Pros
provider_slug: heatpumppros-fyi
slug: heatpumppros-fyi-domain-security
source_filename: heatpumppros-fyi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: heatpumppros.fyi\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 03:43:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: heatpumppros.fyi\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/heatpumppros-fyi/security/heatpumppros-fyi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Heat Pumps
- Homeowners
- Installers
- Energy Efficiency
- Renewable Energy
---
