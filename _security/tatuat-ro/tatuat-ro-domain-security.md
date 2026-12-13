---
api_specs:
- filename: tatuat-ro-openapi-generated.yml
  format: yaml
  label: tatuat.ro API
  slug: tatuat-ro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tatuat-ro/openapi/_ae-authored/tatuat-ro-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: tatuat.ro
  spf: true
hosts:
- cert_expires: Jan 12 11:32:04 2027 GMT
  host: tatuat.ro
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: tatuat.ro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for tatuat.ro, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: tatuat.ro
provider_slug: tatuat-ro
slug: tatuat-ro-domain-security
source_filename: tatuat-ro-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tatuat.ro\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 12 11:32:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: tatuat.ro\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tatuat-ro/security/tatuat-ro-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
