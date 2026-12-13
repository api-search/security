---
api_specs:
- filename: looq-ai-openapi.json
  format: json
  label: Looq AI API
  slug: looq-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/looq-ai/openapi/looq-ai-openapi.json
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: looq.ai
  spf: true
hosts:
- cert_expires: Jan 26 23:03:37 2027 GMT
  host: looq.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Looq AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Looq AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Looq AI
provider_slug: looq-ai
slug: looq-ai-domain-security
source_filename: looq-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: looq.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 23:03:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: looq.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/looq-ai/security/looq-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Spatial AI
- Infrastructure
- Geospatial
- Data Capture
---
