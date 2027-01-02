---
api_specs:
- filename: lotscommerce-com-openapi.yml
  format: yaml
  label: LotsStore API
  slug: lotsstore-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lotscommerce-com/openapi/lotscommerce-com-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-18'
    published: false
  dnssec: false
  domain: lotsstore.app
  spf: true
hosts:
- cert_expires: Jan 20 10:43:19 2027 GMT
  host: lotsstore.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 20 10:43:19 2027 GMT
  host: api.lotsstore.app
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: LotsStore Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LotsStore, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: LotsStore
provider_slug: lotscommerce-com
slug: lotscommerce-com-domain-security
source_filename: lotscommerce-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lotsstore.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 10:43:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.lotsstore.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 10:43:19 2027 GMT\n  hsts: false\ndomains:\n- domain: lotsstore.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-18'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lotscommerce-com/security/lotscommerce-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- E-Commerce
- Software-as-a-Service
- Store Builder
- Low Commission
---
