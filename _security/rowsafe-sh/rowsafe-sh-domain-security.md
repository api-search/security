---
api_specs:
- filename: rowsafe-sh-openapi-generated.yml
  format: yaml
  label: Rowsafe API
  slug: rowsafe-sh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rowsafe-sh/openapi/_ae-authored/rowsafe-sh-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: rowsafe.sh
  spf: true
hosts:
- cert_expires: Feb 20 06:59:11 2027 GMT
  host: rowsafe.sh
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Rowsafe Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rowsafe, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Rowsafe
provider_slug: rowsafe-sh
slug: rowsafe-sh-domain-security
source_filename: rowsafe-sh-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rowsafe.sh\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 06:59:11 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: rowsafe.sh\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rowsafe-sh/security/rowsafe-sh-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Database
- Cloud
- Managed Service
- Open Source
---
