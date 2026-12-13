---
api_specs:
- filename: siima-online-checkout-api-openapi.yml
  format: yaml
  label: Siima Checkout API
  slug: siima-online-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siima-online/openapi/siima-online-checkout-api-openapi.yml
- filename: siima-online-health-api-openapi.yml
  format: yaml
  label: Siima Health API
  slug: siima-online-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siima-online/openapi/siima-online-health-api-openapi.yml
- filename: siima-online-plans-api-openapi.yml
  format: yaml
  label: Siima Plans API
  slug: siima-online-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siima-online/openapi/siima-online-plans-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-11-24'
    index:
    - alpn:
      - h2
      - h3
      target: siima.online
    published: true
  dnssec: false
  domain: siima.online
  spf: true
hosts:
- cert_expires: Feb  2 15:55:17 2027 GMT
  host: siima.online
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Siima Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Siima, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Siima
provider_slug: siima-online
slug: siima-online-domain-security
source_filename: siima-online-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: siima.online\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 15:55:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: siima.online\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: true\n    index:\n    - target: siima.online\n      alpn:\n      - h2\n      - h3\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/siima-online/security/siima-online-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Travel
- eSIM
- Mobile
- Connectivity
- Marketplace
- Company
---
