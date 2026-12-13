---
api_specs:
- filename: webhooktest-net-openapi-generated.yml
  format: yaml
  label: WebhookTest API
  slug: webhooktest-net-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webhooktest-net/openapi/_ae-authored/webhooktest-net-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: webhooktest.net
  spf: true
hosts:
- cert_expires: Feb 18 22:29:51 2027 GMT
  host: webhooktest.net
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: WebhookTest Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WebhookTest, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: WebhookTest
provider_slug: webhooktest-net
slug: webhooktest-net-domain-security
source_filename: webhooktest-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: webhooktest.net\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 22:29:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: webhooktest.net\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/webhooktest-net/security/webhooktest-net-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Webhook
- Testing
- Developer Tools
- No Sign Up
---
