---
api_specs:
- filename: performix-app-performix-site-api-openapi.yml
  format: yaml
  label: Performix Performix Site API
  slug: performix-app-performix-site-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/performix-app/openapi/performix-app-performix-site-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-20'
    published: false
  dnssec: false
  domain: performix.app
  spf: true
hosts:
- cert_expires: Dec 22 13:33:28 2026 GMT
  host: performix.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Performix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Performix, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Performix
provider_slug: performix-app
slug: performix-app-domain-security
source_filename: performix-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: performix.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 22 13:33:28 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: performix.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/performix-app/security/performix-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Analytics
- Artificial Intelligence
- People Analytics
- Performance
---
