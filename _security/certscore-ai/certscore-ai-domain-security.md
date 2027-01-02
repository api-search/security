---
api_specs:
- filename: certscore-ai-auth-api-openapi.yml
  format: yaml
  label: certscore-ai Auth API
  slug: certscore-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/certscore-ai/openapi/certscore-ai-auth-api-openapi.yml
- filename: certscore-ai-diagnostics-api-openapi.yml
  format: yaml
  label: certscore-ai Diagnostics API
  slug: certscore-ai-diagnostics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/certscore-ai/openapi/certscore-ai-diagnostics-api-openapi.yml
- filename: certscore-ai-domains-api-openapi.yml
  format: yaml
  label: certscore-ai Domains API
  slug: certscore-ai-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/certscore-ai/openapi/certscore-ai-domains-api-openapi.yml
- filename: certscore-ai-findings-api-openapi.yml
  format: yaml
  label: certscore-ai Findings API
  slug: certscore-ai-findings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/certscore-ai/openapi/certscore-ai-findings-api-openapi.yml
- filename: certscore-ai-pulse-api-openapi.yml
  format: yaml
  label: certscore-ai Pulse API
  slug: certscore-ai-pulse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/certscore-ai/openapi/certscore-ai-pulse-api-openapi.yml
- filename: certscore-ai-runtime-inventory-api-openapi.yml
  format: yaml
  label: certscore-ai Runtime Inventory API
  slug: certscore-ai-runtime-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/certscore-ai/openapi/certscore-ai-runtime-inventory-api-openapi.yml
- filename: certscore-ai-scans-api-openapi.yml
  format: yaml
  label: certscore-ai Scans API
  slug: certscore-ai-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/certscore-ai/openapi/certscore-ai-scans-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: certscore.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - openai
  - postman
hosts:
- cert_expires: Mar 13 10:04:55 2027 GMT
  host: certscore.ai
  hsts: true
  hsts_max_age: 31536000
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
name: certscore-ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for certscore-ai, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: certscore-ai
provider_slug: certscore-ai
slug: certscore-ai-domain-security
source_filename: certscore-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: certscore.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 10:04:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: certscore.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - openai\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/certscore-ai/security/certscore-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Privacy
- Security
- Scanning
- Compliance
---
