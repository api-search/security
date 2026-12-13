---
api_specs:
- filename: spl-openapi.json
  format: json
  label: SPL National Address Services
  slug: spl-national-address-services
  spec_type: OpenAPI
  url: https://artifacts.apis.io/api360/openapi/spl-openapi.json
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: true
  domain: api360.sa
  spf: true
hosts:
- cert_expires: Mar  1 15:50:48 2027 GMT
  host: api360.sa
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 15 15:56:40 2027 GMT
  host: gate.api360.sa
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: API360 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for API360, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: API360
provider_slug: api360
slug: api360-domain-security
source_filename: api360-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: api360.sa\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 15:50:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: gate.api360.sa\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 15:56:40 2027 GMT\n  hsts: null\ndomains:\n- domain: api360.sa\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/api360/security/api360-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Saudi Arabia
- API Marketplace
- Government APIs
- Open Banking
- Integration
---
