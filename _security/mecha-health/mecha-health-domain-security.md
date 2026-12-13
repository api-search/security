---
api_specs:
- filename: mecha-health-models-api-openapi.yml
  format: yaml
  label: Mecha Health Models API
  slug: mecha-health-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mecha-health/openapi/mecha-health-models-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: mecha-health.ai
  spf: true
hosts:
- cert_expires: Feb 23 14:36:09 2027 GMT
  host: www.mecha-health.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Mecha Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mecha Health, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Mecha Health
provider_slug: mecha-health
slug: mecha-health-domain-security
source_filename: mecha-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mecha-health.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 14:36:09 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: mecha-health.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mecha-health/security/mecha-health-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Healthcare
- Medical Imaging
- Radiology
- Artificial Intelligence
- Foundation Models
- Machine Learning
---
