---
api_specs:
- filename: webhookadmin-com-openapi-generated.yml
  format: yaml
  label: Webhook Admin API
  slug: webhookadmin-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webhookadmin-com/openapi/_ae-authored/webhookadmin-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: true
  domain: webhookadmin.com
  spf: false
hosts:
- cert_expires: Feb 23 02:09:51 2027 GMT
  host: webhookadmin.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Webhook Admin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Webhook Admin, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=none).'
provider_name: Webhook Admin
provider_slug: webhookadmin-com
slug: webhookadmin-com-domain-security
source_filename: webhookadmin-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: webhookadmin.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 02:09:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: webhookadmin.com\n  dnssec: true\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/webhookadmin-com/security/webhookadmin-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Webhook
- Integration
- Software-as-a-Service
- Automation
---
