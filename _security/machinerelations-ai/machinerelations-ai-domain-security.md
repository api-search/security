---
api_specs:
- filename: machinerelations-ai-categories-api-openapi.yml
  format: yaml
  label: Machine Relations Categories API
  slug: machinerelations-ai-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machinerelations-ai/openapi/machinerelations-ai-categories-api-openapi.yml
- filename: machinerelations-ai-domains-api-openapi.yml
  format: yaml
  label: Machine Relations Domains API
  slug: machinerelations-ai-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machinerelations-ai/openapi/machinerelations-ai-domains-api-openapi.yml
- filename: machinerelations-ai-engines-api-openapi.yml
  format: yaml
  label: Machine Relations Engines API
  slug: machinerelations-ai-engines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machinerelations-ai/openapi/machinerelations-ai-engines-api-openapi.yml
- filename: machinerelations-ai-machine-relations-index-api-api-openapi.yml
  format: yaml
  label: Machine Relations Index API
  slug: machinerelations-ai-machine-relations-index-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machinerelations-ai/openapi/machinerelations-ai-machine-relations-index-api-api-openapi.yml
- filename: machinerelations-ai-fidelity-api-openapi.yml
  format: yaml
  label: Machine Relations Fidelity API
  slug: machinerelations-ai-fidelity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machinerelations-ai/openapi/machinerelations-ai-fidelity-api-openapi.yml
- filename: machinerelations-ai-engine-changes-api-openapi.yml
  format: yaml
  label: Machine Relations Engine Changes API
  slug: machinerelations-ai-engine-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machinerelations-ai/openapi/machinerelations-ai-engine-changes-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: machinerelations.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Mar  3 13:53:24 2027 GMT
  host: machinerelations.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Machine Relations Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Machine Relations, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Machine Relations
provider_slug: machinerelations-ai
slug: machinerelations-ai-domain-security
source_filename: machinerelations-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: machinerelations.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 13:53:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: machinerelations.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/machinerelations-ai/security/machinerelations-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Research
- Marketing
- Citations
- Machine-Relations
- Answer Engines
- Open Data
- MCP
---
