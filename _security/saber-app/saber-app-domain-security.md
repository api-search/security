---
api_specs:
- filename: saber-app-openapi-generated.yml
  format: yaml
  label: Saber API
  slug: saber-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saber-app/openapi/_ae-authored/saber-app-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: true
  domain: saber.app
  spf: true
hosts:
- cert_expires: Jan  4 05:52:24 2027 GMT
  host: saber.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Saber Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Saber, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Saber
provider_slug: saber-app
slug: saber-app-domain-security
source_filename: saber-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: saber.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  4 05:52:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: saber.app\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/saber-app/security/saber-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Enterprise
- Platform
- Applied AI
- Automation
---
