---
api_specs:
- filename: produktly-com-api-openapi.json
  format: json
  label: Produktly API API
  slug: produktly-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/produktly-com/openapi/_original/produktly-com-api-openapi.json
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: produktly.com
  spf: true
hosts:
- cert_expires: Feb 16 20:04:51 2027 GMT
  host: produktly.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Produktly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Produktly, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Produktly
provider_slug: produktly-com
slug: produktly-com-domain-security
source_filename: produktly-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: produktly.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 20:04:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: produktly.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/produktly-com/security/produktly-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Software-as-a-Service
- Digital Adoption
- Product-Led Growth
- Helsinki
---
