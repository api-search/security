---
api_specs:
- filename: suntekstore-com-products-json-api-openapi.yml
  format: yaml
  label: SuntekStore Products.json API
  slug: suntekstore-com-products-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suntekstore-com/openapi/suntekstore-com-products-json-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: suntekstore.com
  spf: true
hosts:
- cert_expires: Dec 29 06:05:41 2026 GMT
  host: suntekstore.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SuntekStore Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SuntekStore, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SuntekStore
provider_slug: suntekstore-com
slug: suntekstore-com-domain-security
source_filename: suntekstore-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: suntekstore.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 29 06:05:41 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: suntekstore.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/suntekstore-com/security/suntekstore-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- E-Commerce
- Retail
- Hardware
- Tools
- Parts
---
