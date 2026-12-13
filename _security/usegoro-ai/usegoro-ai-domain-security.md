---
api_specs:
- filename: usegoro-ai-openapi-generated.yml
  format: yaml
  label: Goro API
  slug: usegoro-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usegoro-ai/openapi/_ae-authored/usegoro-ai-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: false
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: usegoro.ai
  spf: false
hosts:
- cert_expires: Feb 23 12:38:33 2027 GMT
  host: usegoro.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Goro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Goro, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Goro
provider_slug: usegoro-ai
slug: usegoro-ai-domain-security
source_filename: usegoro-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: usegoro.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 12:38:33 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: usegoro.ai\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/usegoro-ai/security/usegoro-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- MCP
- Data
- Tools
- Integration
---
