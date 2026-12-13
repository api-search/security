---
api_specs:
- filename: seneschal-space-openapi-generated.yml
  format: yaml
  label: Seneschal API
  slug: seneschal-space-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seneschal-space/openapi/_ae-authored/seneschal-space-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: seneschal.space
  spf: true
hosts:
- cert_expires: Dec 26 16:19:45 2026 GMT
  host: seneschal.space
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Seneschal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Seneschal, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Seneschal
provider_slug: seneschal-space
slug: seneschal-space-domain-security
source_filename: seneschal-space-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: seneschal.space\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 26 16:19:45 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: seneschal.space\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/seneschal-space/security/seneschal-space-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Payments
- Webhook
- Cryptocurrency
- Agent Tools
- OpenAPI
---
