---
api_specs:
- filename: teletraff-com-v1-openapi.json
  format: json
  label: TeleTraff Public API V1 API
  slug: teletraff-public-api-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teletraff-com/openapi/_original/teletraff-com-v1-openapi.json
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: teletraff.com
  spf: true
hosts:
- cert_expires: Feb  9 21:50:38 2027 GMT
  host: teletraff.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TeleTraff Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TeleTraff, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: TeleTraff
provider_slug: teletraff-com
slug: teletraff-com-domain-security
source_filename: teletraff-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: teletraff.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 21:50:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: teletraff.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/teletraff-com/security/teletraff-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Telegram
- Automation
- Artificial Intelligence
- Marketing
- Software-as-a-Service
---
