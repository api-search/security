---
api_specs:
- filename: momnt-sponsor-api-openapi.yml
  format: yaml
  label: Momnt Sponsor API
  slug: momnt-sponsor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/momnt/openapi/momnt-sponsor-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: momnt.com
  spf: true
hosts:
- cert_expires: Mar  9 05:15:26 2027 GMT
  host: www.momnt.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Momnt Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Momnt, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Momnt
provider_slug: momnt
slug: momnt-domain-security
source_filename: momnt-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.momnt.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 05:15:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: momnt.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/momnt/security/momnt-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fintech
- Financing
- Merchant Services
- Consumer Loans
---
