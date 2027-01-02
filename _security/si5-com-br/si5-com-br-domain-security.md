---
api_specs:
- filename: si5-com-br-products-api-openapi.yml
  format: yaml
  label: SI5 Products API
  slug: si5-com-br-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/si5-com-br/openapi/si5-com-br-products-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-19'
    published: false
  dnssec: false
  domain: si5.com.br
  spf: false
hosts:
- cert_expires: Mar  3 05:24:16 2027 GMT
  host: si5.com.br
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  3 05:24:16 2027 GMT
  host: global.si5.com.br
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: SI5 Global Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SI5 Global, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: SI5 Global
provider_slug: si5-com-br
slug: si5-com-br-domain-security
source_filename: si5-com-br-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: si5.com.br\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 05:24:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: global.si5.com.br\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 05:24:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: si5.com.br\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-19'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/si5-com-br/security/si5-com-br-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Retail
- ERP
- Inventory
- Tax Compliance
- Brazil
---
