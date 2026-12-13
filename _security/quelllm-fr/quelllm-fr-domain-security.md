---
api_specs:
- filename: quelllm-fr-openapi-generated.yml
  format: yaml
  label: QuelLLM API
  slug: quelllm-fr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quelllm-fr/openapi/_ae-authored/quelllm-fr-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: quelllm.fr
  spf: true
hosts:
- cert_expires: Jan 26 17:39:48 2027 GMT
  host: quelllm.fr
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: QuelLLM Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for QuelLLM, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: QuelLLM
provider_slug: quelllm-fr
slug: quelllm-fr-domain-security
source_filename: quelllm-fr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: quelllm.fr\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 17:39:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: quelllm.fr\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quelllm-fr/security/quelllm-fr-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- LLM
- Local AI
- AI Kits
- RAG
- Open Source
- Hardware guides
---
