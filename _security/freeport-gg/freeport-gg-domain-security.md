---
api_specs:
- filename: freeport-gg-api-openapi.json
  format: json
  label: Freeport Seller API API
  slug: freeport-seller-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freeport-gg/openapi/_original/freeport-gg-api-openapi.json
description: ''
domains:
- caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: true
  domain: freeport.gg
  spf: true
hosts:
- cert_expires: Jan 27 19:57:40 2027 GMT
  host: freeport.gg
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Freeport Marketplace Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Freeport Marketplace, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Freeport Marketplace
provider_slug: freeport-gg
slug: freeport-gg-domain-security
source_filename: freeport-gg-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: freeport.gg\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 19:57:40 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: freeport.gg\n  dnssec: true\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/freeport-gg/security/freeport-gg-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Gaming
- Marketplace
- Virtual Goods
---
