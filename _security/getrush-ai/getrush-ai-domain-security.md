---
api_specs:
- filename: getrush-ai-api-openapi.json
  format: json
  label: Rush API API
  slug: rush-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getrush-ai/openapi/_original/getrush-ai-api-openapi.json
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-12'
    published: false
  dnssec: false
  domain: getrush.ai
  spf: true
hosts:
- cert_expires: Mar  5 04:59:38 2027 GMT
  host: getrush.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Rush Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rush, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Rush
provider_slug: getrush-ai
slug: getrush-ai-domain-security
source_filename: getrush-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-12'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getrush.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 04:59:38 2027 GMT\n  hsts: false\ndomains:\n- domain: getrush.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-12'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/getrush-ai/security/getrush-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Platform
- Agents
- Automation
- Cloud
---
