---
api_specs:
- filename: worthbase-app-openapi-generated.yml
  format: yaml
  label: Worthbase API
  slug: worthbase-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worthbase-app/openapi/_ae-authored/worthbase-app-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: worthbase.app
  spf: true
hosts:
- cert_expires: Feb 25 05:42:03 2027 GMT
  host: worthbase.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Worthbase Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Worthbase, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Worthbase
provider_slug: worthbase-app
slug: worthbase-app-domain-security
source_filename: worthbase-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: worthbase.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 05:42:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: worthbase.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/worthbase-app/security/worthbase-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Wealth Management
- Portfolio Tracking
- AI Integration
- Household Finance
---
