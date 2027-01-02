---
api_specs:
- filename: aiagencies-fyi-academy-api-openapi.yml
  format: yaml
  label: AIAgencies Academy API
  slug: aiagencies-fyi-academy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiagencies-fyi/openapi/aiagencies-fyi-academy-api-openapi.yml
- filename: aiagencies-fyi-admin-api-openapi.yml
  format: yaml
  label: AIAgencies Admin API
  slug: aiagencies-fyi-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiagencies-fyi/openapi/aiagencies-fyi-admin-api-openapi.yml
- filename: aiagencies-fyi-categories-api-openapi.yml
  format: yaml
  label: AIAgencies Categories API
  slug: aiagencies-fyi-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiagencies-fyi/openapi/aiagencies-fyi-categories-api-openapi.yml
- filename: aiagencies-fyi-certificates-api-openapi.yml
  format: yaml
  label: AIAgencies Certificates API
  slug: aiagencies-fyi-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiagencies-fyi/openapi/aiagencies-fyi-certificates-api-openapi.yml
- filename: aiagencies-fyi-listings-api-openapi.yml
  format: yaml
  label: AIAgencies Listings API
  slug: aiagencies-fyi-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiagencies-fyi/openapi/aiagencies-fyi-listings-api-openapi.yml
- filename: aiagencies-fyi-places-api-openapi.yml
  format: yaml
  label: AIAgencies Places API
  slug: aiagencies-fyi-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiagencies-fyi/openapi/aiagencies-fyi-places-api-openapi.yml
- filename: aiagencies-fyi-product-categories-api-openapi.yml
  format: yaml
  label: AIAgencies Product Categories API
  slug: aiagencies-fyi-product-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiagencies-fyi/openapi/aiagencies-fyi-product-categories-api-openapi.yml
- filename: aiagencies-fyi-products-api-openapi.yml
  format: yaml
  label: AIAgencies Products API
  slug: aiagencies-fyi-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiagencies-fyi/openapi/aiagencies-fyi-products-api-openapi.yml
- filename: aiagencies-fyi-sources-api-openapi.yml
  format: yaml
  label: AIAgencies Sources API
  slug: aiagencies-fyi-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiagencies-fyi/openapi/aiagencies-fyi-sources-api-openapi.yml
- filename: aiagencies-fyi-sponsor-api-openapi.yml
  format: yaml
  label: AIAgencies Sponsor API
  slug: aiagencies-fyi-sponsor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiagencies-fyi/openapi/aiagencies-fyi-sponsor-api-openapi.yml
- filename: aiagencies-fyi-stats-api-openapi.yml
  format: yaml
  label: AIAgencies Stats API
  slug: aiagencies-fyi-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aiagencies-fyi/openapi/aiagencies-fyi-stats-api-openapi.yml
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
  domain: aiagencies.fyi
  mta_sts: true
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 27 21:10:49 2027 GMT
  host: aiagencies.fyi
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
name: AIAgencies Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AIAgencies, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: AIAgencies
provider_slug: aiagencies-fyi
slug: aiagencies-fyi-domain-security
source_filename: aiagencies-fyi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aiagencies.fyi\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 21:10:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: aiagencies.fyi\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aiagencies-fyi/security/aiagencies-fyi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Directory
- Marketplace
- Agencies
- Services
- Company
---
