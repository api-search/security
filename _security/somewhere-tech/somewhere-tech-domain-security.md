---
api_specs:
- filename: somewhere-tech-openapi-generated.yml
  format: yaml
  label: Somewhere HQ, Inc. API
  slug: somewhere-tech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/somewhere-tech/openapi/_ae-authored/somewhere-tech-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: somewhere.tech
  spf: true
hosts:
- cert_expires: Jan 26 16:32:07 2027 GMT
  host: somewhere.tech
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Somewhere HQ, Inc. Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Somewhere HQ, Inc., probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Somewhere HQ, Inc.
provider_slug: somewhere-tech
slug: somewhere-tech-domain-security
source_filename: somewhere-tech-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: somewhere.tech\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 16:32:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: somewhere.tech\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/somewhere-tech/security/somewhere-tech-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cloud
- Artificial Intelligence
- Platform
- Deployment
- Automation
---
