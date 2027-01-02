---
api_specs:
- filename: hatchable-site-intent-check-api-openapi.yml
  format: yaml
  label: IntentGuard Intent Check API
  slug: hatchable-site-intent-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hatchable-site/openapi/hatchable-site-intent-check-api-openapi.yml
- filename: hatchable-site-route-api-openapi.yml
  format: yaml
  label: IntentGuard Route API
  slug: hatchable-site-route-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hatchable-site/openapi/hatchable-site-route-api-openapi.yml
- filename: hatchable-site-router-preview-api-openapi.yml
  format: yaml
  label: IntentGuard Router Preview API
  slug: hatchable-site-router-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hatchable-site/openapi/hatchable-site-router-preview-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hatchable.site
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: May 20 23:59:59 2027 GMT
  host: intentguard.hatchable.site
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: IntentGuard Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for IntentGuard, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: IntentGuard
provider_slug: hatchable-site
slug: hatchable-site-domain-security
source_filename: hatchable-site-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: intentguard.hatchable.site\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 20 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: hatchable.site\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hatchable-site/security/hatchable-site-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Agents
- Model Routing
- Cost Optimization
- x402
- MCP
- A2A
- Pay-per-call
- Prompt Optimization
- Agentic Payments
---
