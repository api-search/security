---
api_specs:
- filename: classactionhero-app-openapi.yml
  format: yaml
  label: Class Action Hero Settlements API
  slug: settlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/classactionhero-app/openapi/classactionhero-app-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: classactionhero.app
  spf: true
hosts:
- cert_expires: Feb 11 17:18:02 2027 GMT
  host: classactionhero.app
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Class Action Hero Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Class Action Hero, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Class Action Hero
provider_slug: classactionhero-app
slug: classactionhero-app-domain-security
source_filename: classactionhero-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: classactionhero.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 17:18:02 2027 GMT\n  hsts: false\ndomains:\n- domain: classactionhero.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/classactionhero-app/security/classactionhero-app-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Class Actions
- Legal
- Settlement
- Consumer Protection
- Open Data
- MCP
---
