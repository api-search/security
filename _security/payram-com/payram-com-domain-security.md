---
api_specs:
- filename: payram-com-openapi-generated.yml
  format: yaml
  label: PayRam API
  slug: payram-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payram-com/openapi/_ae-authored/payram-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: false
  dnssec: false
  domain: payram.com
  spf: true
hosts:
- cert_expires: Feb 10 23:07:44 2027 GMT
  host: payram.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PayRam Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PayRam, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: PayRam
provider_slug: payram-com
slug: payram-com-domain-security
source_filename: payram-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: payram.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 23:07:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: payram.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n"
source_yaml_url: https://artifacts.apis.io/payram-com/security/payram-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Payments
- Cryptocurrency
- Self-Hosted
- AI Agents
- Open Source
---
