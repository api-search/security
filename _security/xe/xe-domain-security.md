---
api_specs:
- filename: xe-currency-data-openapi.yml
  format: yaml
  label: Xe Currency Data API
  slug: currency-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xe/openapi/xe-currency-data-openapi.yml
- filename: xe-payments-openapi.yml
  format: yaml
  label: Xe Pay API
  slug: payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xe/openapi/xe-payments-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: xe.com
  spf: true
hosts:
- cert_expires: Feb  7 23:59:59 2027 GMT
  host: www.xe.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Apr 28 23:59:59 2027 GMT
  host: developers.xe.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jun 21 10:47:59 2027 GMT
  host: xecdapi.xe.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Xe Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Xe, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Xe
provider_slug: xe
slug: xe-domain-security
source_filename: xe-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.xe.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.xe.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: xecdapi.xe.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 21 10:47:59 2027 GMT\n  hsts: null\ndomains:\n- domain: xe.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xe/security/xe-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Currency
- Fintech
- Embedded
---
