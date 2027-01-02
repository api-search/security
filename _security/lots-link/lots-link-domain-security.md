---
api_specs:
- filename: lots-link-lotslink-api-openapi.yml
  format: yaml
  label: LotsLink API
  slug: lots-link-lotslink-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lots-link/openapi/lots-link-lotslink-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-18'
    published: false
  dnssec: false
  domain: lots.link
  spf: false
hosts:
- cert_expires: Mar  7 10:16:09 2027 GMT
  host: lots.link
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  7 10:16:09 2027 GMT
  host: api.lots.link
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: LotsLink Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LotsLink, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: LotsLink
provider_slug: lots-link
slug: lots-link-domain-security
source_filename: lots-link-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lots.link\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 10:16:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.lots.link\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 10:16:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: lots.link\n  dnssec: false\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-18'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lots-link/security/lots-link-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- URL Shorteners
- QR Codes
- Analytics
- AI Agents
---
