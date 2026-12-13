---
api_specs:
- filename: rawa-ai-api-openapi.json
  format: json
  label: Orchestrator API API
  slug: orchestrator-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rawa-ai/openapi/_original/rawa-ai-api-openapi.json
description: ''
domains:
- caa:
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:elie@rawa.ai"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: true
  domain: rawa.ai
  spf: true
hosts:
- cert_expires: Dec 31 01:20:39 2026 GMT
  host: rawa.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Rawa Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rawa, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Rawa
provider_slug: rawa-ai
slug: rawa-ai-domain-security
source_filename: rawa-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rawa.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 31 01:20:39 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: rawa.ai\n  dnssec: true\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:elie@rawa.ai\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rawa-ai/security/rawa-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Marketing
- Enterprise
- Content
- Platform
---
