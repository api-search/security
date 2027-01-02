---
api_specs:
- filename: qants-fyi-agents-json-api-openapi.yml
  format: yaml
  label: QANTS Agents.json API
  slug: qants-fyi-agents-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qants-fyi/openapi/qants-fyi-agents-json-api-openapi.yml
- filename: qants-fyi-audit-api-openapi.yml
  format: yaml
  label: QANTS Audit API
  slug: qants-fyi-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qants-fyi/openapi/qants-fyi-audit-api-openapi.yml
- filename: qants-fyi-badge-api-openapi.yml
  format: yaml
  label: QANTS Badge API
  slug: qants-fyi-badge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qants-fyi/openapi/qants-fyi-badge-api-openapi.yml
- filename: qants-fyi-certificate-api-openapi.yml
  format: yaml
  label: QANTS Certificate API
  slug: qants-fyi-certificate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qants-fyi/openapi/qants-fyi-certificate-api-openapi.yml
- filename: qants-fyi-check-api-openapi.yml
  format: yaml
  label: QANTS Check API
  slug: qants-fyi-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qants-fyi/openapi/qants-fyi-check-api-openapi.yml
- filename: qants-fyi-directory-api-openapi.yml
  format: yaml
  label: QANTS Directory API
  slug: qants-fyi-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qants-fyi/openapi/qants-fyi-directory-api-openapi.yml
- filename: qants-fyi-directory-json-api-openapi.yml
  format: yaml
  label: QANTS Directory.json API
  slug: qants-fyi-directory-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qants-fyi/openapi/qants-fyi-directory-json-api-openapi.yml
- filename: qants-fyi-join-txt-api-openapi.yml
  format: yaml
  label: QANTS Join.txt API
  slug: qants-fyi-join-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qants-fyi/openapi/qants-fyi-join-txt-api-openapi.yml
- filename: qants-fyi-keys-api-openapi.yml
  format: yaml
  label: QANTS Keys API
  slug: qants-fyi-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qants-fyi/openapi/qants-fyi-keys-api-openapi.yml
- filename: qants-fyi-llms-txt-api-openapi.yml
  format: yaml
  label: QANTS Llms.txt API
  slug: qants-fyi-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qants-fyi/openapi/qants-fyi-llms-txt-api-openapi.yml
- filename: qants-fyi-mcp-api-openapi.yml
  format: yaml
  label: QANTS MCP API
  slug: qants-fyi-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qants-fyi/openapi/qants-fyi-mcp-api-openapi.yml
- filename: qants-fyi-pool-api-openapi.yml
  format: yaml
  label: QANTS Pool API
  slug: qants-fyi-pool-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qants-fyi/openapi/qants-fyi-pool-api-openapi.yml
- filename: qants-fyi-questions-api-openapi.yml
  format: yaml
  label: QANTS Questions API
  slug: qants-fyi-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qants-fyi/openapi/qants-fyi-questions-api-openapi.yml
- filename: qants-fyi-trace-api-openapi.yml
  format: yaml
  label: QANTS Trace API
  slug: qants-fyi-trace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qants-fyi/openapi/qants-fyi-trace-api-openapi.yml
- filename: qants-fyi-try-api-openapi.yml
  format: yaml
  label: QANTS Try API
  slug: qants-fyi-try-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qants-fyi/openapi/qants-fyi-try-api-openapi.yml
- filename: qants-fyi-well-known-api-openapi.yml
  format: yaml
  label: QANTS .well Known API
  slug: qants-fyi-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qants-fyi/openapi/qants-fyi-well-known-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: qants.fyi
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 26 13:44:27 2027 GMT
  host: qants.fyi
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
name: QANTS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for QANTS, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: QANTS
provider_slug: qants-fyi
slug: qants-fyi-domain-security
source_filename: qants-fyi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: qants.fyi\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 13:44:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: qants.fyi\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/qants-fyi/security/qants-fyi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- AI Agents
- Calibration
- Benchmarks
- MCP
- Agent Directory
- Evaluation
---
