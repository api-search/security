---
api_specs:
- filename: chowdeck-openapi-generated.yml
  format: yaml
  label: Chowdeck API
  slug: chowdeck-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chowdeck/openapi/_ae-authored/chowdeck-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: chowdeck.com
  spf: true
hosts:
- cert_expires: Feb 21 23:59:59 2027 GMT
  host: chowdeck.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Chowdeck Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Chowdeck, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Chowdeck
provider_slug: chowdeck
slug: chowdeck-domain-security
source_filename: chowdeck-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: chowdeck.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: chowdeck.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/chowdeck/security/chowdeck-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Food Delivery
- Grocery
- Marketplace
- Nigeria
- E-Commerce
---
