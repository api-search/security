---
api_specs:
- filename: toolvend-dev-openapi-generated.yml
  format: yaml
  label: Toolvend API
  slug: toolvend-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolvend-dev/openapi/_ae-authored/toolvend-dev-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: toolvend.dev
  spf: true
hosts:
- cert_expires: Feb 18 15:07:55 2027 GMT
  host: toolvend.dev
  hsts: true
  hsts_max_age: 0
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Toolvend Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Toolvend, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Toolvend
provider_slug: toolvend-dev
slug: toolvend-dev-domain-security
source_filename: toolvend-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: toolvend.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 15:07:55 2027 GMT\n  hsts: true\n  hsts_max_age: 0\ndomains:\n- domain: toolvend.dev\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/toolvend-dev/security/toolvend-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Utility
- Blockchain
- Payments
- Infrastructure
---
