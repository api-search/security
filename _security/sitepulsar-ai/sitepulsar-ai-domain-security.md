---
api_specs:
- filename: sitepulsar-ai-audit-api-openapi.yml
  format: yaml
  label: SitePulsar Audit API
  slug: sitepulsar-ai-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sitepulsar-ai/openapi/sitepulsar-ai-audit-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: sitepulsar.ai
  spf: true
hosts:
- cert_expires: Jan 30 22:50:11 2027 GMT
  host: sitepulsar.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SitePulsar Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SitePulsar, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SitePulsar
provider_slug: sitepulsar-ai
slug: sitepulsar-ai-domain-security
source_filename: sitepulsar-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sitepulsar.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 22:50:11 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: sitepulsar.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sitepulsar-ai/security/sitepulsar-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Agent Readiness
- Auditing
- Software-as-a-Service
- Analytics
---
