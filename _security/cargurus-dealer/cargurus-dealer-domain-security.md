---
api_specs:
- filename: cargurus-dealer-car-selector-api-openapi.yml
  format: yaml
  label: CarGurus Car Selector API
  slug: cargurus-dealer-car-selector-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cargurus-dealer/openapi/cargurus-dealer-car-selector-api-openapi.yml
- filename: cargurus-dealer-dealer-reviews-api-openapi.yml
  format: yaml
  label: CarGurus Dealer Reviews API
  slug: cargurus-dealer-dealer-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cargurus-dealer/openapi/cargurus-dealer-dealer-reviews-api-openapi.yml
- filename: cargurus-dealer-dealer-stats-api-openapi.yml
  format: yaml
  label: CarGurus Dealer Stats API
  slug: cargurus-dealer-dealer-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cargurus-dealer/openapi/cargurus-dealer-dealer-stats-api-openapi.yml
- filename: cargurus-dealer-instant-market-value-api-openapi.yml
  format: yaml
  label: CarGurus Instant Market Value API
  slug: cargurus-dealer-instant-market-value-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cargurus-dealer/openapi/cargurus-dealer-instant-market-value-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cargurus.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - miro
  - openai
  - stripe
hosts:
- cert_expires: Jun 13 14:00:28 2027 GMT
  host: www.cargurus.com
  hsts: true
  hsts_max_age: 3153600000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: CarGurus Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CarGurus, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: CarGurus
provider_slug: cargurus-dealer
slug: cargurus-dealer-domain-security
source_filename: cargurus-dealer-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cargurus.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 13 14:00:28 2027 GMT\n  hsts: true\n  hsts_max_age: 3153600000\ndomains:\n- domain: cargurus.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - miro\n  - openai\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cargurus-dealer/security/cargurus-dealer-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Automotive
- Marketplace
- Car Listings
- Dealers
- Vehicle Pricing
- Reviews
- Inventory
---
