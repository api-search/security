---
api_specs:
- filename: arena-club-openapi-generated.yml
  format: yaml
  label: Arena Club API
  slug: arena-club-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arena-club/openapi/_ae-authored/arena-club-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: arenaclub.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: zendesk.com
  spf: true
hosts:
- cert_expires: Mar  5 00:28:32 2027 GMT
  host: arenaclub.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 23 17:59:55 2027 GMT
  host: developer.zendesk.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Arena Club Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Arena Club, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Arena Club
provider_slug: arena-club
slug: arena-club-domain-security
source_filename: arena-club-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: arenaclub.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 00:28:32 2027 GMT\n  hsts: null\n- host: developer.zendesk.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 17:59:55 2027 GMT\n  hsts: false\ndomains:\n- domain: arenaclub.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n- domain: zendesk.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/arena-club/security/arena-club-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Collectibles
- Trading Cards
- Marketplace
- E-Commerce
- Sports
- Grading
- Consumer
---
