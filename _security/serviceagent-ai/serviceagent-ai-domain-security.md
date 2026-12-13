---
api_specs:
- filename: serviceagent-ai-openapi-generated.yml
  format: yaml
  label: ServiceAgent API
  slug: serviceagent-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serviceagent-ai/openapi/_ae-authored/serviceagent-ai-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: serviceagent.ai
  spf: true
hosts:
- cert_expires: Feb 14 19:09:34 2027 GMT
  host: serviceagent.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ServiceAgent Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ServiceAgent, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ServiceAgent
provider_slug: serviceagent-ai
slug: serviceagent-ai-domain-security
source_filename: serviceagent-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: serviceagent.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 19:09:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: serviceagent.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/serviceagent-ai/security/serviceagent-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Home Services
- Automation
- Software-as-a-Service
- Service Management
---
