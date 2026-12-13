---
api_specs:
- filename: tollbridge-app-paid-api-openapi.yml
  format: yaml
  label: Tollbridge Paid API
  slug: tollbridge-app-paid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tollbridge-app/openapi/tollbridge-app-paid-api-openapi.yml
- filename: tollbridge-app-platform-api-openapi.yml
  format: yaml
  label: Tollbridge Platform API
  slug: tollbridge-app-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tollbridge-app/openapi/tollbridge-app-platform-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: tollbridge.app
  spf: true
hosts:
- cert_expires: Jan 15 02:18:31 2027 GMT
  host: tollbridge.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tollbridge Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tollbridge, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Tollbridge
provider_slug: tollbridge-app
slug: tollbridge-app-domain-security
source_filename: tollbridge-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tollbridge.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 02:18:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tollbridge.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tollbridge-app/security/tollbridge-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cryptocurrency
- Probabilities
- Data
- Analytics
---
