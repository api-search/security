---
api_specs:
- filename: renewly-gg-openapi-generated.yml
  format: yaml
  label: Renewly API
  slug: renewly-gg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/renewly-gg/openapi/_ae-authored/renewly-gg-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: renewly.gg
  spf: true
hosts:
- cert_expires: Dec 22 13:34:03 2026 GMT
  host: renewly.gg
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Renewly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Renewly, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Renewly
provider_slug: renewly-gg
slug: renewly-gg-domain-security
source_filename: renewly-gg-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: renewly.gg\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 22 13:34:03 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: renewly.gg\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/renewly-gg/security/renewly-gg-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Software-as-a-Service
- Vendor Management
- Contract Renewal
- Automation
- B2B
---
