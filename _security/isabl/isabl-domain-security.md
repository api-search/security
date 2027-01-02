---
api_specs:
- filename: isabl-openapi-generated.yml
  format: yaml
  label: Isabl API
  slug: isabl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isabl/openapi/_ae-authored/isabl-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: isabl.io
  spf: true
hosts:
- cert_expires: Feb  8 13:12:54 2027 GMT
  host: isabl.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Isabl Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Isabl, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Isabl
provider_slug: isabl
slug: isabl-domain-security
source_filename: isabl-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: isabl.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 13:12:54 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: isabl.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/isabl/security/isabl-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Oncology
- Diagnostics
- Genomics
- Healthcare
---
