---
api_specs:
- filename: axal-account-api-openapi.yml
  format: yaml
  label: Axal Account API
  slug: axal-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axal/openapi/axal-account-api-openapi.yml
- filename: axal-boards-api-openapi.yml
  format: yaml
  label: Axal Boards API
  slug: axal-boards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axal/openapi/axal-boards-api-openapi.yml
- filename: axal-orders-api-openapi.yml
  format: yaml
  label: Axal Orders API
  slug: axal-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axal/openapi/axal-orders-api-openapi.yml
- filename: axal-quotes-api-openapi.yml
  format: yaml
  label: Axal Quotes API
  slug: axal-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axal/openapi/axal-quotes-api-openapi.yml
- filename: axal-substitutions-api-openapi.yml
  format: yaml
  label: Axal Substitutions API
  slug: axal-substitutions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axal/openapi/axal-substitutions-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: axal.ai
  spf: false
hosts:
- cert_expires: Jan 15 21:10:50 2027 GMT
  host: www.axal.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Axal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Axal, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Axal
provider_slug: axal
slug: axal-domain-security
source_filename: axal-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.axal.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 21:10:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: axal.ai\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/axal/security/axal-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- PCB
- Assembly
- Manufacturing
- Rapid-Prototype
---
