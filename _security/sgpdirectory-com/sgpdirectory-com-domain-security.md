---
api_specs:
- filename: sgpdirectory-com-entities-api-openapi.yml
  format: yaml
  label: sgpdirectory-com Entities API
  slug: sgpdirectory-com-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sgpdirectory-com/openapi/sgpdirectory-com-entities-api-openapi.yml
- filename: sgpdirectory-com-ssic-api-openapi.yml
  format: yaml
  label: sgpdirectory-com SSIC API
  slug: sgpdirectory-com-ssic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sgpdirectory-com/openapi/sgpdirectory-com-ssic-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dnssec: false
  domain: sgpdirectory.com
  spf: true
hosts:
- cert_expires: Jan 20 05:57:07 2027 GMT
  host: sgpdirectory.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: sgpdirectory-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for sgpdirectory-com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: sgpdirectory-com
provider_slug: sgpdirectory-com
slug: sgpdirectory-com-domain-security
source_filename: sgpdirectory-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-10-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sgpdirectory.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 05:57:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sgpdirectory.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n"
source_yaml_url: https://artifacts.apis.io/sgpdirectory-com/security/sgpdirectory-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Directory
- Singapore
- Business
---
