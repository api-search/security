---
api_specs:
- filename: lots-business-openapi.yml
  format: yaml
  label: LotsBusiness API
  slug: lots-business-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lots-business/openapi/lots-business-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-18'
    published: false
  dnssec: false
  domain: lots.business
  spf: false
hosts:
- cert_expires: Mar  7 22:49:52 2027 GMT
  host: lots.business
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  7 22:49:52 2027 GMT
  host: api.lots.business
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: LotsBusiness Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LotsBusiness, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: LotsBusiness
provider_slug: lots-business
slug: lots-business-domain-security
source_filename: lots-business-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lots.business\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 22:49:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.lots.business\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 22:49:52 2027 GMT\n  hsts: false\ndomains:\n- domain: lots.business\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  spf: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-18'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lots-business/security/lots-business-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Business
- Websites
- Artificial Intelligence
- Email
- Branding
---
