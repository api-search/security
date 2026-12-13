---
api_specs:
- filename: saikyo-exchange-public-api-openapi.yml
  format: yaml
  label: SAIKYO Exchange Public API
  slug: saikyo-exchange-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saikyo-exchange/openapi/saikyo-exchange-public-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: true
  domain: saikyo.exchange
  spf: true
hosts:
- cert_expires: Jan 29 18:34:30 2027 GMT
  host: saikyo.exchange
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SAIKYO Exchange Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SAIKYO Exchange, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: SAIKYO Exchange
provider_slug: saikyo-exchange
slug: saikyo-exchange-domain-security
source_filename: saikyo-exchange-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: saikyo.exchange\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 18:34:30 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: saikyo.exchange\n  dnssec: true\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/saikyo-exchange/security/saikyo-exchange-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Cryptocurrency
- Exchange
- Russia
- AML
- KYC
---
