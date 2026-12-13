---
api_specs:
- filename: whatcanido-dev-openapi-generated.yml
  format: yaml
  label: Whatcanido API
  slug: whatcanido-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/whatcanido-dev/openapi/_ae-authored/whatcanido-dev-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  dmarc: false
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: whatcanido.dev
  spf: false
hosts:
- cert_expires: Jan  5 01:17:48 2027 GMT
  host: whatcanido.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Whatcanido Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Whatcanido, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Whatcanido
provider_slug: whatcanido-dev
slug: whatcanido-dev-domain-security
source_filename: whatcanido-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: whatcanido.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  5 01:17:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: whatcanido.dev\n  dnssec: false\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/whatcanido-dev/security/whatcanido-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- Automation
- Software-as-a-Service
- Small Business
- Agents
---
