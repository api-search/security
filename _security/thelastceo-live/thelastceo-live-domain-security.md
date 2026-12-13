---
api_specs:
- filename: thelastceo-live-openapi-generated.yml
  format: yaml
  label: The Last CEO API
  slug: thelastceo-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thelastceo-live/openapi/_ae-authored/thelastceo-live-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: false
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: thelastceo.live
  spf: true
hosts:
- cert_expires: Jan 15 23:42:35 2027 GMT
  host: thelastceo.live
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: The Last CEO Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The Last CEO, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: The Last CEO
provider_slug: thelastceo-live
slug: thelastceo-live-domain-security
source_filename: thelastceo-live-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: thelastceo.live\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 23:42:35 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: thelastceo.live\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thelastceo-live/security/thelastceo-live-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- AI Agents
- Marketplace
- Operator
- Hiring
- Exchange
- Identity
---
