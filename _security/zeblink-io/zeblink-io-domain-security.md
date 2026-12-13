---
api_specs:
- filename: zeblink-io-v1-openapi.json
  format: json
  label: Zebra API V1 API
  slug: zebra-api-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeblink-io/openapi/_original/zeblink-io-v1-openapi.json
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: zeblink.io
  spf: true
hosts:
- cert_expires: Jan 15 06:40:52 2027 GMT
  host: zeblink.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Zebra Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zebra, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Zebra
provider_slug: zeblink-io
slug: zeblink-io-domain-security
source_filename: zeblink-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zeblink.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 06:40:52 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: zeblink.io\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zeblink-io/security/zeblink-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Short Link
- URL Shortening
- QR Codes
- Privacy
---
