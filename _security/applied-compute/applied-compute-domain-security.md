---
api_specs:
- filename: applied-compute-openapi-generated.yml
  format: yaml
  label: Applied Compute API
  slug: applied-compute-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/applied-compute/openapi/_ae-authored/applied-compute-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: appliedcompute.com
  spf: true
hosts:
- cert_expires: Feb  1 07:48:57 2027 GMT
  host: www.appliedcompute.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Applied Compute Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Applied Compute, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Applied Compute
provider_slug: applied-compute
slug: applied-compute-domain-security
source_filename: applied-compute-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.appliedcompute.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 07:48:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: appliedcompute.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/applied-compute/security/applied-compute-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Machine Learning
- LLM
- Model Training
- Inference
- AI Agents
- Enterprise AI
- Fine-Tuning
- Reinforcement Learning
---
