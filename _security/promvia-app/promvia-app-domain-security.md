---
api_specs:
- filename: promvia-app-openapi-generated.yml
  format: yaml
  label: Promvia AI API
  slug: promvia-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promvia-app/openapi/_ae-authored/promvia-app-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: promvia.app
  spf: true
hosts:
- cert_expires: Jan 17 17:41:29 2027 GMT
  host: promvia.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Promvia AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Promvia AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Promvia AI
provider_slug: promvia-app
slug: promvia-app-domain-security
source_filename: promvia-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: promvia.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 17:41:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: promvia.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/promvia-app/security/promvia-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Visibility
- Analytics
- Brands
- Marketing
- Company
---
