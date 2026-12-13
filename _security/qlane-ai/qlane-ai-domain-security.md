---
api_specs:
- filename: qlane-ai-openapi-generated.yml
  format: yaml
  label: Qlane API
  slug: qlane-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qlane-ai/openapi/_ae-authored/qlane-ai-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: qlane.ai
  spf: true
hosts:
- cert_expires: Jan  2 13:27:50 2027 GMT
  host: qlane.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Qlane Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Qlane, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Qlane
provider_slug: qlane-ai
slug: qlane-ai-domain-security
source_filename: qlane-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: qlane.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  2 13:27:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: qlane.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/qlane-ai/security/qlane-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI QA
- Pull Request Testing
- Sandbox Testing
---
