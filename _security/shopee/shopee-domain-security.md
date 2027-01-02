---
api_specs:
- filename: shopee-openapi-generated.yml
  format: yaml
  label: Shopee API
  slug: shopee-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shopee/openapi/_ae-authored/shopee-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-12'
    published: false
  dnssec: false
  domain: shopee.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-12'
    published: false
  dnssec: false
  domain: shopeemobile.com
  spf: true
hosts:
- cert_expires: May 14 11:18:56 2027 GMT
  host: shopee.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 14 10:07:35 2027 GMT
  host: open.shopee.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan  6 12:21:09 2027 GMT
  host: partner.shopeemobile.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Shopee Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Shopee, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Shopee
provider_slug: shopee
slug: shopee-domain-security
source_filename: shopee-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: shopee.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 14 11:18:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: open.shopee.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 10:07:35 2027 GMT\n  hsts: false\n- host: partner.shopeemobile.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  6 12:21:09 2027 GMT\n  hsts: null\ndomains:\n- domain: shopee.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-12'\n    published: false\n- domain: shopeemobile.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-12'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shopee/security/shopee-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- E-Commerce
- Marketplace
- Southeast Asia
- Cross-Border
- Order
- Product
- Logistics
- Shopee
---
