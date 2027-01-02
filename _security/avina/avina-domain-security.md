---
api_specs:
- filename: avina-account-api-openapi.yml
  format: yaml
  label: Avina Account API
  slug: avina-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avina/openapi/avina-account-api-openapi.yml
- filename: avina-answers-api-openapi.yml
  format: yaml
  label: Avina Answers API
  slug: avina-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avina/openapi/avina-answers-api-openapi.yml
- filename: avina-company-search-api-openapi.yml
  format: yaml
  label: Avina Company search API
  slug: avina-company-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avina/openapi/avina-company-search-api-openapi.yml
- filename: avina-enrichment-api-openapi.yml
  format: yaml
  label: Avina Enrichment API
  slug: avina-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avina/openapi/avina-enrichment-api-openapi.yml
- filename: avina-people-search-api-openapi.yml
  format: yaml
  label: Avina People search API
  slug: avina-people-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avina/openapi/avina-people-search-api-openapi.yml
- filename: avina-personas-api-openapi.yml
  format: yaml
  label: Avina Personas API
  slug: avina-personas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avina/openapi/avina-personas-api-openapi.yml
- filename: avina-workspaces-api-openapi.yml
  format: yaml
  label: Avina Workspaces API
  slug: avina-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avina/openapi/avina-workspaces-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: avina.io
  spf: true
hosts:
- cert_expires: Jan 25 03:24:15 2027 GMT
  host: www.avina.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  2 05:28:18 2027 GMT
  host: docs.avina.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 17 23:59:59 2027 GMT
  host: api.avina.io
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Avina Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Avina, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Avina
provider_slug: avina
slug: avina-domain-security
source_filename: avina-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.avina.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 03:24:15 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.avina.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 05:28:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.avina.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: avina.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/avina/security/avina-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Sales Intelligence
- Buying Signals
- Go-To-Market
- B2B Data
- Lead Generation
- Artificial Intelligence
- Sales
---
