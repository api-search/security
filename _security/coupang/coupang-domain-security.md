---
api_specs:
- filename: coupang-openapi-generated.yml
  format: yaml
  label: Coupang API
  slug: coupang-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupang/openapi/_ae-authored/coupang-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: coupang.com
  spf: true
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: coupangcorp.com
  spf: false
hosts:
- cert_expires: May 12 23:59:59 2027 GMT
  host: www.coupang.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  5 23:59:59 2027 GMT
  host: developers.coupangcorp.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Apr  8 23:59:59 2027 GMT
  host: api-gateway.coupang.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Coupang Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Coupang, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Coupang
provider_slug: coupang
slug: coupang-domain-security
source_filename: coupang-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.coupang.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 12 23:59:59 2027 GMT\n  hsts: null\n- host: developers.coupangcorp.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api-gateway.coupang.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  8 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: coupang.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n- domain: coupangcorp.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/coupang/security/coupang-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cancellation
- E-Commerce
- South Korea
- Marketplace
- OpenAPI
- Order
- Product
- Returns
- Sellers
- Settlement
- Vendors
---
