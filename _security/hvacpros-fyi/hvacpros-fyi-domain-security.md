---
api_specs:
- filename: hvacpros-fyi-academy-api-openapi.yml
  format: yaml
  label: HVAC Pros Academy API
  slug: hvacpros-fyi-academy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hvacpros-fyi/openapi/hvacpros-fyi-academy-api-openapi.yml
- filename: hvacpros-fyi-admin-api-openapi.yml
  format: yaml
  label: HVAC Pros Admin API
  slug: hvacpros-fyi-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hvacpros-fyi/openapi/hvacpros-fyi-admin-api-openapi.yml
- filename: hvacpros-fyi-categories-api-openapi.yml
  format: yaml
  label: HVAC Pros Categories API
  slug: hvacpros-fyi-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hvacpros-fyi/openapi/hvacpros-fyi-categories-api-openapi.yml
- filename: hvacpros-fyi-certificates-api-openapi.yml
  format: yaml
  label: HVAC Pros Certificates API
  slug: hvacpros-fyi-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hvacpros-fyi/openapi/hvacpros-fyi-certificates-api-openapi.yml
- filename: hvacpros-fyi-listings-api-openapi.yml
  format: yaml
  label: HVAC Pros Listings API
  slug: hvacpros-fyi-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hvacpros-fyi/openapi/hvacpros-fyi-listings-api-openapi.yml
- filename: hvacpros-fyi-places-api-openapi.yml
  format: yaml
  label: HVAC Pros Places API
  slug: hvacpros-fyi-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hvacpros-fyi/openapi/hvacpros-fyi-places-api-openapi.yml
- filename: hvacpros-fyi-product-categories-api-openapi.yml
  format: yaml
  label: HVAC Pros Product Categories API
  slug: hvacpros-fyi-product-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hvacpros-fyi/openapi/hvacpros-fyi-product-categories-api-openapi.yml
- filename: hvacpros-fyi-products-api-openapi.yml
  format: yaml
  label: HVAC Pros Products API
  slug: hvacpros-fyi-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hvacpros-fyi/openapi/hvacpros-fyi-products-api-openapi.yml
- filename: hvacpros-fyi-sources-api-openapi.yml
  format: yaml
  label: HVAC Pros Sources API
  slug: hvacpros-fyi-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hvacpros-fyi/openapi/hvacpros-fyi-sources-api-openapi.yml
- filename: hvacpros-fyi-sponsor-api-openapi.yml
  format: yaml
  label: HVAC Pros Sponsor API
  slug: hvacpros-fyi-sponsor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hvacpros-fyi/openapi/hvacpros-fyi-sponsor-api-openapi.yml
- filename: hvacpros-fyi-stats-api-openapi.yml
  format: yaml
  label: HVAC Pros Stats API
  slug: hvacpros-fyi-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hvacpros-fyi/openapi/hvacpros-fyi-stats-api-openapi.yml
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
  domain: hvacpros.fyi
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 00:07:49 2027 GMT
  host: hvacpros.fyi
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
name: HVAC Pros Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HVAC Pros, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: HVAC Pros
provider_slug: hvacpros-fyi
slug: hvacpros-fyi-domain-security
source_filename: hvacpros-fyi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hvacpros.fyi\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 00:07:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: hvacpros.fyi\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hvacpros-fyi/security/hvacpros-fyi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- HVAC
- Contractors
- Maintenance
- Repair
- Installations
---
