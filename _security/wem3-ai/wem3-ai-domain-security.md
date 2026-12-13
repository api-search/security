---
api_specs:
- filename: wem3-ai-agent-api-openapi.yml
  format: yaml
  label: WEM Agent API
  slug: wem3-ai-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wem3-ai/openapi/wem3-ai-agent-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: wem3.ai
  spf: true
hosts:
- cert_expires: Jan 19 19:32:22 2027 GMT
  host: wem3.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: WEM Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WEM, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: WEM
provider_slug: wem3-ai
slug: wem3-ai-domain-security
source_filename: wem3-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wem3.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 19:32:22 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: wem3.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wem3-ai/security/wem3-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Shopping comparison
- Affiliate Marketing
- Price Comparison
---
