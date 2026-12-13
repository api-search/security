---
api_specs:
- filename: tommos-ai-openapi-generated.yml
  format: yaml
  label: Tommos API
  slug: tommos-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tommos-ai/openapi/_ae-authored/tommos-ai-openapi-generated.yml
description: ''
domains:
- caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: false
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: tommos.ai
  spf: false
hosts:
- cert_expires: Jan 25 18:16:51 2027 GMT
  host: tommos.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tommos Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tommos, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Tommos
provider_slug: tommos-ai
slug: tommos-ai-domain-security
source_filename: tommos-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tommos.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 18:16:51 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: tommos.ai\n  dnssec: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tommos-ai/security/tommos-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- Sales
- Automation
- B2B
- CRM
- Platform
---
