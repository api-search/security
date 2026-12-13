---
api_specs:
- filename: skylit-ai-account-api-openapi.yml
  format: yaml
  label: Skylit Account API
  slug: skylit-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skylit-ai/openapi/skylit-ai-account-api-openapi.yml
- filename: skylit-ai-heatmap-api-openapi.yml
  format: yaml
  label: Skylit Heatmap API
  slug: skylit-ai-heatmap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skylit-ai/openapi/skylit-ai-heatmap-api-openapi.yml
- filename: skylit-ai-meta-api-openapi.yml
  format: yaml
  label: Skylit Meta API
  slug: skylit-ai-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skylit-ai/openapi/skylit-ai-meta-api-openapi.yml
- filename: skylit-ai-tempest-api-openapi.yml
  format: yaml
  label: Skylit Tempest API
  slug: skylit-ai-tempest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skylit-ai/openapi/skylit-ai-tempest-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: skylit.ai
  spf: true
hosts:
- cert_expires: Jan 17 23:59:59 2027 GMT
  host: skylit.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Skylit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Skylit, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Skylit
provider_slug: skylit-ai
slug: skylit-ai-domain-security
source_filename: skylit-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: skylit.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: skylit.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/skylit-ai/security/skylit-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Fintech
- Artificial Intelligence
- Trading
- Market Data
- Platform
---
