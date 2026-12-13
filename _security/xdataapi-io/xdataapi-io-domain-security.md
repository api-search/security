---
api_specs:
- filename: xdataapi-io-api-openapi.json
  format: json
  label: xdataapi.io API API
  slug: xdataapi-io-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xdataapi-io/openapi/_original/xdataapi-io-api-openapi.json
description: ''
domains:
- caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: xdataapi.io
  spf: true
hosts:
- cert_expires: Feb 19 09:17:41 2027 GMT
  host: xdataapi.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: XDataAPI.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for XDataAPI.io, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: XDataAPI.io
provider_slug: xdataapi-io
slug: xdataapi-io-domain-security
source_filename: xdataapi-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: xdataapi.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 09:17:41 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: xdataapi.io\n  dnssec: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xdataapi-io/security/xdataapi-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- read-only API
- Twitter Data
- Credit Pricing
---
