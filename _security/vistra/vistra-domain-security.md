---
api_specs:
- filename: vistra-documents-api-openapi.yml
  format: yaml
  label: Vistra Documents API
  slug: vistra-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistra/openapi/vistra-documents-api-openapi.yml
- filename: vistra-incorporations-api-openapi.yml
  format: yaml
  label: Vistra Incorporations API
  slug: vistra-incorporations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vistra/openapi/vistra-incorporations-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: vistra.com
  spf: true
hosts:
- cert_expires: Feb  3 07:14:45 2027 GMT
  host: www.vistra.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 24 09:44:20 2027 GMT
  host: help.vistra.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
- host: api.vistra.com
  https: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Vistra Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vistra, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Vistra
provider_slug: vistra
slug: vistra-domain-security
source_filename: vistra-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.vistra.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 07:14:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: help.vistra.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 09:44:20 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.vistra.com\n  https: false\ndomains:\n- domain: vistra.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vistra/security/vistra-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Compliance
- Corporate Services
- Entity Management
- Finance
- Fortune 500
- Legal
---
