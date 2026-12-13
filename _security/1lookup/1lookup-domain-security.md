---
api_specs:
- filename: 1lookup-openapi.yml
  format: yaml
  label: 1lookup.dev API
  slug: 1lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1lookup/openapi/1lookup-openapi.yml
description: ''
domains:
- caa:
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: 1lookup.dev
  spf: false
hosts:
- cert_expires: Feb 17 19:06:56 2027 GMT
  host: 1lookup.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 17 19:07:48 2027 GMT
  host: api.1lookup.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 17 19:08:10 2027 GMT
  host: mcp.1lookup.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: 1lookup.dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 1lookup.dev, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: 1lookup.dev
provider_slug: 1lookup
slug: 1lookup-domain-security
source_filename: 1lookup-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: 1lookup.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 19:06:56 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.1lookup.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 19:07:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: mcp.1lookup.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 19:08:10 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: 1lookup.dev\n  dnssec: false\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/1lookup/security/1lookup-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Phone Validation
- Email Verification
- IP Intelligence
- Data Enrichment
- Company Data
- Fraud and Risk
- Public Registries
- MCP / agent-native
- REST API
---
