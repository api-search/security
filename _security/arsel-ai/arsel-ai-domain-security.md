---
api_specs:
- filename: arsel-ai-openapi.yml
  format: yaml
  label: Arsel API
  slug: arsel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arsel-ai/openapi/arsel-ai-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: arsel.ai
  spf: true
hosts:
- cert_expires: Jan 27 21:25:33 2027 GMT
  host: arsel.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Arsel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Arsel, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Arsel
provider_slug: arsel-ai
slug: arsel-ai-domain-security
source_filename: arsel-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: arsel.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 21:25:33 2027 GMT\n  hsts: false\ndomains:\n- domain: arsel.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/arsel-ai/security/arsel-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Email Marketing
- Artificial Intelligence
- Automation
- Software-as-a-Service
---
