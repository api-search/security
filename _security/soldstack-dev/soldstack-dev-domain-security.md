---
api_specs:
- filename: soldstack-dev-comps-api-openapi.yml
  format: yaml
  label: SoldStack Comps API
  slug: soldstack-dev-comps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soldstack-dev/openapi/soldstack-dev-comps-api-openapi.yml
- filename: soldstack-dev-values-api-openapi.yml
  format: yaml
  label: SoldStack Values API
  slug: soldstack-dev-values-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soldstack-dev/openapi/soldstack-dev-values-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: soldstack.dev
  spf: true
hosts:
- cert_expires: Jan 11 15:24:41 2027 GMT
  host: soldstack.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SoldStack Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SoldStack, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SoldStack
provider_slug: soldstack-dev
slug: soldstack-dev-domain-security
source_filename: soldstack-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: soldstack.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 15:24:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: soldstack.dev\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/soldstack-dev/security/soldstack-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Marketplace
- Fashion
- Resale
- Data
---
