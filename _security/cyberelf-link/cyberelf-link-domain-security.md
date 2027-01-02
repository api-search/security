---
api_specs:
- filename: cyberelf-link-catalog-api-openapi.yml
  format: yaml
  label: Cyberelf Labs Catalog API
  slug: cyberelf-link-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberelf-link/openapi/cyberelf-link-catalog-api-openapi.yml
- filename: cyberelf-link-counterexample-api-openapi.yml
  format: yaml
  label: Cyberelf Labs Counterexample API
  slug: cyberelf-link-counterexample-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberelf-link/openapi/cyberelf-link-counterexample-api-openapi.yml
- filename: cyberelf-link-examples-api-openapi.yml
  format: yaml
  label: Cyberelf Labs Examples API
  slug: cyberelf-link-examples-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberelf-link/openapi/cyberelf-link-examples-api-openapi.yml
- filename: cyberelf-link-gate-api-openapi.yml
  format: yaml
  label: Cyberelf Labs Gate API
  slug: cyberelf-link-gate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberelf-link/openapi/cyberelf-link-gate-api-openapi.yml
- filename: cyberelf-link-health-api-openapi.yml
  format: yaml
  label: Cyberelf Labs Health API
  slug: cyberelf-link-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberelf-link/openapi/cyberelf-link-health-api-openapi.yml
- filename: cyberelf-link-health-report-api-openapi.yml
  format: yaml
  label: Cyberelf Labs Health Report API
  slug: cyberelf-link-health-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberelf-link/openapi/cyberelf-link-health-report-api-openapi.yml
- filename: cyberelf-link-inspect-api-openapi.yml
  format: yaml
  label: Cyberelf Labs Inspect API
  slug: cyberelf-link-inspect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberelf-link/openapi/cyberelf-link-inspect-api-openapi.yml
- filename: cyberelf-link-leakage-api-openapi.yml
  format: yaml
  label: Cyberelf Labs Leakage API
  slug: cyberelf-link-leakage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberelf-link/openapi/cyberelf-link-leakage-api-openapi.yml
- filename: cyberelf-link-mcp-api-openapi.yml
  format: yaml
  label: Cyberelf Labs MCP API
  slug: cyberelf-link-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberelf-link/openapi/cyberelf-link-mcp-api-openapi.yml
- filename: cyberelf-link-memory-api-openapi.yml
  format: yaml
  label: Cyberelf Labs Memory API
  slug: cyberelf-link-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberelf-link/openapi/cyberelf-link-memory-api-openapi.yml
- filename: cyberelf-link-open-bench-api-openapi.yml
  format: yaml
  label: Cyberelf Labs Open Bench API
  slug: cyberelf-link-open-bench-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberelf-link/openapi/cyberelf-link-open-bench-api-openapi.yml
- filename: cyberelf-link-replay-api-openapi.yml
  format: yaml
  label: Cyberelf Labs Replay API
  slug: cyberelf-link-replay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberelf-link/openapi/cyberelf-link-replay-api-openapi.yml
- filename: cyberelf-link-report-card-api-openapi.yml
  format: yaml
  label: Cyberelf Labs Report Card API
  slug: cyberelf-link-report-card-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberelf-link/openapi/cyberelf-link-report-card-api-openapi.yml
- filename: cyberelf-link-safepatch-api-openapi.yml
  format: yaml
  label: Cyberelf Labs Safepatch API
  slug: cyberelf-link-safepatch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberelf-link/openapi/cyberelf-link-safepatch-api-openapi.yml
- filename: cyberelf-link-stats-api-openapi.yml
  format: yaml
  label: Cyberelf Labs Stats API
  slug: cyberelf-link-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberelf-link/openapi/cyberelf-link-stats-api-openapi.yml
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
  domain: cyberelf.link
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 28 00:16:51 2027 GMT
  host: cyberelf.link
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 07:34:32 2027 GMT
  host: whetstone.cyberelf.link
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Cyberelf Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cyberelf Labs, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Cyberelf Labs
provider_slug: cyberelf-link
slug: cyberelf-link-domain-security
source_filename: cyberelf-link-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cyberelf.link\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 00:16:51 2027 GMT\n  hsts: false\n- host: whetstone.cyberelf.link\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 07:34:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: cyberelf.link\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cyberelf-link/security/cyberelf-link-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
