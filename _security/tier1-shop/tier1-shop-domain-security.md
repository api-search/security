---
api_specs:
- filename: tier1-shop-openapi.json
  format: json
  label: Tier1 Shop API
  slug: tier1-shop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tier1-shop/openapi/tier1-shop-openapi.json
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: tier1.shop
  spf: true
hosts:
- cert_expires: Jan 12 10:23:21 2027 GMT
  host: tier1.shop
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tier1 Shop Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tier1 Shop, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Tier1 Shop
provider_slug: tier1-shop
slug: tier1-shop-domain-security
source_filename: tier1-shop-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tier1.shop\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 12 10:23:21 2027 GMT\n  hsts: false\ndomains:\n- domain: tier1.shop\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tier1-shop/security/tier1-shop-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- SEO
- PBN
---
