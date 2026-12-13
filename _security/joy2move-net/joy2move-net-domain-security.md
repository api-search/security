---
api_specs:
- filename: joy2move-net-catalog-api-openapi.yml
  format: yaml
  label: Joy2Move Catalog API
  slug: joy2move-net-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/joy2move-net/openapi/joy2move-net-catalog-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: false
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: joy2move.net
  spf: true
hosts:
- cert_expires: Jan 27 08:56:56 2027 GMT
  host: www.joy2move.net
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Joy2Move Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Joy2Move, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Joy2Move
provider_slug: joy2move-net
slug: joy2move-net-domain-security
source_filename: joy2move-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.joy2move.net\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 08:56:56 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: joy2move.net\n  dnssec: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/joy2move-net/security/joy2move-net-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Fitness
- Workouts
---
