---
api_specs:
- filename: scalefast-openapi-generated.yml
  format: yaml
  label: ESW API
  slug: scalefast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scalefast/openapi/_ae-authored/scalefast-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: false
  domain: esw.com
  spf: true
hosts:
- cert_expires: Feb  9 09:54:45 2027 GMT
  host: esw.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ESW Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ESW, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ESW
provider_slug: scalefast
slug: scalefast-domain-security
source_filename: scalefast-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: esw.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 09:54:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: esw.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scalefast/security/scalefast-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- E-Commerce
- Platform
- International
- B2B
---
