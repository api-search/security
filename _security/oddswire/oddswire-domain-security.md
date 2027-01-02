---
api_specs:
- filename: oddswire-account-api-openapi.yml
  format: yaml
  label: Oddswire Account API
  slug: oddswire-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddswire/openapi/oddswire-account-api-openapi.yml
- filename: oddswire-bookmakers-api-openapi.yml
  format: yaml
  label: Oddswire Bookmakers API
  slug: oddswire-bookmakers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddswire/openapi/oddswire-bookmakers-api-openapi.yml
- filename: oddswire-competitions-api-openapi.yml
  format: yaml
  label: Oddswire Competitions API
  slug: oddswire-competitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddswire/openapi/oddswire-competitions-api-openapi.yml
- filename: oddswire-fair-api-openapi.yml
  format: yaml
  label: Oddswire Fair API
  slug: oddswire-fair-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddswire/openapi/oddswire-fair-api-openapi.yml
- filename: oddswire-fixtures-api-openapi.yml
  format: yaml
  label: Oddswire Fixtures API
  slug: oddswire-fixtures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddswire/openapi/oddswire-fixtures-api-openapi.yml
- filename: oddswire-mappings-api-openapi.yml
  format: yaml
  label: Oddswire Mappings API
  slug: oddswire-mappings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddswire/openapi/oddswire-mappings-api-openapi.yml
- filename: oddswire-markets-api-openapi.yml
  format: yaml
  label: Oddswire Markets API
  slug: oddswire-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddswire/openapi/oddswire-markets-api-openapi.yml
- filename: oddswire-odds-api-openapi.yml
  format: yaml
  label: Oddswire Odds API
  slug: oddswire-odds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddswire/openapi/oddswire-odds-api-openapi.yml
- filename: oddswire-participants-api-openapi.yml
  format: yaml
  label: Oddswire Participants API
  slug: oddswire-participants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddswire/openapi/oddswire-participants-api-openapi.yml
- filename: oddswire-sports-api-openapi.yml
  format: yaml
  label: Oddswire Sports API
  slug: oddswire-sports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oddswire/openapi/oddswire-sports-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: oddswire.io
  spf: true
hosts:
- cert_expires: Mar  9 22:45:46 2027 GMT
  host: oddswire.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Oddswire Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Oddswire, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Oddswire
provider_slug: oddswire
slug: oddswire-domain-security
source_filename: oddswire-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: oddswire.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 22:45:46 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: oddswire.io\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/oddswire/security/oddswire-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Sports
- Odds
- Data
- Analytics
---
