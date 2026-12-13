---
api_specs:
- filename: dealboard-openapi.yml
  format: yaml
  label: Dealboard API
  slug: dealboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dealboard/openapi/dealboard-openapi.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: getdealboard.com
  spf: true
hosts:
- cert_expires: Feb  6 07:46:20 2027 GMT
  host: getdealboard.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 10 11:27:20 2027 GMT
  host: app.getdealboard.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Dealboard Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dealboard, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Dealboard
provider_slug: dealboard
slug: dealboard-domain-security
source_filename: dealboard-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getdealboard.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 07:46:20 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: app.getdealboard.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 11:27:20 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: getdealboard.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dealboard/security/dealboard-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- CRM
- Sales
- Artificial Intelligence
- Integration
---
