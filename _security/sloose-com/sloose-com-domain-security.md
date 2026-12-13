---
api_specs:
- filename: sloose-com-openapi-generated.yml
  format: yaml
  label: Sloose API
  slug: sloose-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sloose-com/openapi/_ae-authored/sloose-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: sloose.com
  spf: true
hosts:
- cert_expires: Feb 14 02:15:15 2027 GMT
  host: sloose.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sloose Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sloose, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Sloose
provider_slug: sloose-com
slug: sloose-com-domain-security
source_filename: sloose-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sloose.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 02:15:15 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: sloose.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sloose-com/security/sloose-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Spreadsheets
- CRM
- Zoho
---
