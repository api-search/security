---
api_specs:
- filename: todowl-com-openapi-generated.yml
  format: yaml
  label: ToDowl API
  slug: todowl-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/todowl-com/openapi/_ae-authored/todowl-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: todowl.com
  spf: true
hosts:
- cert_expires: Jan 17 16:56:51 2027 GMT
  host: todowl.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ToDowl Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ToDowl, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ToDowl
provider_slug: todowl-com
slug: todowl-com-domain-security
source_filename: todowl-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: todowl.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 16:56:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: todowl.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/todowl-com/security/todowl-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Calendar
- Notes
- AI Assistant
- Integration
---
