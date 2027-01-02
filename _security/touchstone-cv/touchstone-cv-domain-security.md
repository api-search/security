---
api_specs:
- filename: touchstone-cv-agent-api-openapi.yml
  format: yaml
  label: Touchstone Agent API
  slug: touchstone-cv-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/touchstone-cv/openapi/touchstone-cv-agent-api-openapi.yml
- filename: touchstone-cv-auth-api-openapi.yml
  format: yaml
  label: Touchstone Auth API
  slug: touchstone-cv-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/touchstone-cv/openapi/touchstone-cv-auth-api-openapi.yml
- filename: touchstone-cv-checkpoint-api-openapi.yml
  format: yaml
  label: Touchstone Checkpoint API
  slug: touchstone-cv-checkpoint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/touchstone-cv/openapi/touchstone-cv-checkpoint-api-openapi.yml
- filename: touchstone-cv-cosign-api-openapi.yml
  format: yaml
  label: Touchstone Cosign API
  slug: touchstone-cv-cosign-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/touchstone-cv/openapi/touchstone-cv-cosign-api-openapi.yml
- filename: touchstone-cv-d-api-openapi.yml
  format: yaml
  label: Touchstone D API
  slug: touchstone-cv-d-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/touchstone-cv/openapi/touchstone-cv-d-api-openapi.yml
- filename: touchstone-cv-mcp-api-openapi.yml
  format: yaml
  label: Touchstone MCP API
  slug: touchstone-cv-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/touchstone-cv/openapi/touchstone-cv-mcp-api-openapi.yml
- filename: touchstone-cv-recorders-api-openapi.yml
  format: yaml
  label: Touchstone Recorders API
  slug: touchstone-cv-recorders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/touchstone-cv/openapi/touchstone-cv-recorders-api-openapi.yml
- filename: touchstone-cv-well-known-api-openapi.yml
  format: yaml
  label: Touchstone .well Known API
  slug: touchstone-cv-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/touchstone-cv/openapi/touchstone-cv-well-known-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: touchstone.cv
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  3 13:32:50 2027 GMT
  host: touchstone.cv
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
name: Touchstone Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Touchstone, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Touchstone
provider_slug: touchstone-cv
slug: touchstone-cv-domain-security
source_filename: touchstone-cv-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: touchstone.cv\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 13:32:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: touchstone.cv\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/touchstone-cv/security/touchstone-cv-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- Security
- Data Integrity
- Audit Trail
- Black Box
---
