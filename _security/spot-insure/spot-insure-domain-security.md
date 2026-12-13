---
api_specs:
- filename: spot-insure-public-information-api-openapi.yml
  format: yaml
  label: Spot Public information API
  slug: spot-insure-public-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spot-insure/openapi/spot-insure-public-information-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: spot.insure
  spf: true
hosts:
- cert_expires: Jan 31 02:00:47 2027 GMT
  host: spot.insure
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Spot Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Spot, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Spot
provider_slug: spot-insure
slug: spot-insure-domain-security
source_filename: spot-insure-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spot.insure\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 02:00:47 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: spot.insure\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spot-insure/security/spot-insure-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Insurance
- Artificial Intelligence
- Startups
- Commercial
- Software-as-a-Service
---
