---
api_specs:
- filename: haddock-catalog-api-openapi.yml
  format: yaml
  label: haddock Catalog API
  slug: haddock-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haddock/openapi/haddock-catalog-api-openapi.yml
- filename: haddock-orders-api-openapi.yml
  format: yaml
  label: haddock Orders API
  slug: haddock-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haddock/openapi/haddock-orders-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: haddock.app
  spf: true
hosts:
- cert_expires: Feb 15 23:59:59 2027 GMT
  host: haddock.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 21 17:29:06 2027 GMT
  host: pos-api.haddock.app
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: haddock Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for haddock, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: haddock
provider_slug: haddock
slug: haddock-domain-security
source_filename: haddock-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: haddock.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: pos-api.haddock.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 17:29:06 2027 GMT\n  hsts: null\ndomains:\n- domain: haddock.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/haddock/security/haddock-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Restaurants
- Hospitality
- Artificial Intelligence
- Restaurant Management
- Accounting
- Procurement
- Inventory
---
