---
api_specs:
- filename: cars4me-ru-openapi.json
  format: json
  label: Cars4Me Read-Only API
  slug: cars4me-read-only-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cars4me-ru/openapi/cars4me-ru-openapi.json
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: cars4me.ru
  spf: false
hosts:
- cert_expires: Feb 21 10:12:31 2027 GMT
  host: cars4me.ru
  hsts: true
  hsts_max_age: 86400
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Cars4Me Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cars4Me, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Cars4Me
provider_slug: cars4me-ru
slug: cars4me-ru-domain-security
source_filename: cars4me-ru-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cars4me.ru\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 10:12:31 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\ndomains:\n- domain: cars4me.ru\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cars4me-ru/security/cars4me-ru-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Car Rental
- Russia
- Irkutsk
- Self-Drive
---
