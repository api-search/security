---
api_specs:
- filename: worklore-dev-openapi-generated.yml
  format: yaml
  label: Worklore API
  slug: worklore-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worklore-dev/openapi/_ae-authored/worklore-dev-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: worklore.dev
  spf: true
hosts:
- cert_expires: Feb 13 23:59:59 2027 GMT
  host: worklore.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Worklore Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Worklore, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Worklore
provider_slug: worklore-dev
slug: worklore-dev-domain-security
source_filename: worklore-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: worklore.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: worklore.dev\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/worklore-dev/security/worklore-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Agents
- Automation
- Testing
- Analytics
- OAuth
- Serverless
- Python
- Amazon Web Services
---
