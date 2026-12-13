---
api_specs:
- filename: payaion-com-aion-api-openapi.yml
  format: yaml
  label: Payaion Aion API
  slug: payaion-com-aion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payaion-com/openapi/payaion-com-aion-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dnssec: false
  domain: payaion.com
  spf: true
hosts:
- cert_expires: Feb 13 16:48:26 2027 GMT
  host: payaion.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Payaion Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Payaion, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Payaion
provider_slug: payaion-com
slug: payaion-com-domain-security
source_filename: payaion-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: payaion.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 16:48:26 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: payaion.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n"
source_yaml_url: https://artifacts.apis.io/payaion-com/security/payaion-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- File Sharing
- Privacy
- Encryption
- Marketplace
---
