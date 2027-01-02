---
api_specs:
- filename: lecto-ai-account-api-openapi.yml
  format: yaml
  label: Lecto Account API
  slug: lecto-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lecto-ai/openapi/lecto-ai-account-api-openapi.yml
- filename: lecto-ai-json-api-openapi.yml
  format: yaml
  label: Lecto JSON API
  slug: lecto-ai-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lecto-ai/openapi/lecto-ai-json-api-openapi.yml
- filename: lecto-ai-text-api-openapi.yml
  format: yaml
  label: Lecto Text API
  slug: lecto-ai-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lecto-ai/openapi/lecto-ai-text-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: lecto.ai
  spf: true
hosts:
- cert_expires: Jan 15 13:52:53 2027 GMT
  host: lecto.ai
  hsts: true
  hsts_max_age: 31556926
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Lecto Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lecto, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Lecto
provider_slug: lecto-ai
slug: lecto-ai-domain-security
source_filename: lecto-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lecto.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 13:52:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: lecto.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lecto-ai/security/lecto-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Translation
- LLM
- Multilingual
---
