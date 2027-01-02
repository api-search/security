---
api_specs:
- filename: modularai-openapi-generated.yml
  format: yaml
  label: Modular API
  slug: modularai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modularai/openapi/_ae-authored/modularai-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: true
  domain: modular.com
  spf: true
hosts:
- cert_expires: Feb  9 18:34:52 2027 GMT
  host: www.modular.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Modular Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Modular, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Modular
provider_slug: modularai
slug: modularai-domain-security
source_filename: modularai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.modular.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 18:34:52 2027 GMT\n  hsts: false\ndomains:\n- domain: modular.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/modularai/security/modularai-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Inference
- AI Infrastructure
- GPU
- Cloud
- Model Serving
- Heterogeneous Compute
- LLM
- AI Agents
---
