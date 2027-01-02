---
api_specs:
- filename: normstack-io-attestations-api-openapi.yml
  format: yaml
  label: NormStack Attestations API
  slug: normstack-io-attestations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normstack-io/openapi/normstack-io-attestations-api-openapi.yml
- filename: normstack-io-badge-api-openapi.yml
  format: yaml
  label: NormStack Badge API
  slug: normstack-io-badge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normstack-io/openapi/normstack-io-badge-api-openapi.yml
- filename: normstack-io-crawl-api-openapi.yml
  format: yaml
  label: NormStack Crawl API
  slug: normstack-io-crawl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normstack-io/openapi/normstack-io-crawl-api-openapi.yml
- filename: normstack-io-health-api-openapi.yml
  format: yaml
  label: NormStack Health API
  slug: normstack-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normstack-io/openapi/normstack-io-health-api-openapi.yml
- filename: normstack-io-mcp-api-openapi.yml
  format: yaml
  label: NormStack MCP API
  slug: normstack-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normstack-io/openapi/normstack-io-mcp-api-openapi.yml
- filename: normstack-io-pipeline-api-openapi.yml
  format: yaml
  label: NormStack Pipeline API
  slug: normstack-io-pipeline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normstack-io/openapi/normstack-io-pipeline-api-openapi.yml
- filename: normstack-io-scan-api-openapi.yml
  format: yaml
  label: NormStack Scan API
  slug: normstack-io-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normstack-io/openapi/normstack-io-scan-api-openapi.yml
- filename: normstack-io-well-known-api-openapi.yml
  format: yaml
  label: NormStack .well Known API
  slug: normstack-io-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normstack-io/openapi/normstack-io-well-known-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: normstack.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 04:19:44 2027 GMT
  host: normstack.io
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
name: NormStack Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NormStack, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: NormStack
provider_slug: normstack-io
slug: normstack-io-domain-security
source_filename: normstack-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: normstack.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 04:19:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: normstack.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/normstack-io/security/normstack-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Compliance
- Accessibility
- WCAG
- GDPR
- Security
- AI Act
- MCP
- CI/CD
---
