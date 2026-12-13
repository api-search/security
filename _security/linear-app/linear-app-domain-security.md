---
api_specs:
- filename: linear-app-openapi-generated.yml
  format: yaml
  label: Linear API
  slug: linear-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linear-app/openapi/_ae-authored/linear-app-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: linear.app
  spf: true
hosts:
- cert_expires: Mar  7 07:37:17 2027 GMT
  host: linear.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Linear Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Linear, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Linear
provider_slug: linear-app
slug: linear-app-domain-security
source_filename: linear-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: linear.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 07:37:17 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: linear.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/linear-app/security/linear-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Project Management
- Issue Tracking
- Productivity
- Software-as-a-Service
- GraphQL
- Developer Tools
- Agents
---
