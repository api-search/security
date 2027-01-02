---
api_specs:
- filename: catch-club-openapi-generated.yml
  format: yaml
  label: Catch.Club API
  slug: catch-club-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/catch-club/openapi/_ae-authored/catch-club-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-19'
    published: false
  dnssec: true
  domain: catch.club
  spf: true
hosts:
- cert_expires: Mar 14 10:55:19 2027 GMT
  host: catch.club
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Catch.Club Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Catch.Club, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Catch.Club
provider_slug: catch-club
slug: catch-club-domain-security
source_filename: catch-club-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: catch.club\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 10:55:19 2027 GMT\n  hsts: false\ndomains:\n- domain: catch.club\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-19'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/catch-club/security/catch-club-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Domains
- Domain Auctions
- Domain Backorders
- DNS
- Registrars
---
