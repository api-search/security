---
api_specs:
- filename: wellfred-com-openapi.json
  format: json
  label: WellFred API
  slug: wellfred-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wellfred-com/openapi/wellfred-com-openapi.json
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: wellfred.com
  spf: true
hosts:
- cert_expires: Feb 13 21:51:35 2027 GMT
  host: wellfred.com
  hsts: true
  hsts_max_age: 86400
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Wellfred Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wellfred, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Wellfred
provider_slug: wellfred-com
slug: wellfred-com-domain-security
source_filename: wellfred-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wellfred.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 21:51:35 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\ndomains:\n- domain: wellfred.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wellfred-com/security/wellfred-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Marketplace
- Local Services
- Costa-Rica
- Experience
---
