---
api_specs:
- filename: dcssquared-com-a2a-api-openapi.yml
  format: yaml
  label: Dunn Creative Services A2a API
  slug: dcssquared-com-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dcssquared-com/openapi/dcssquared-com-a2a-api-openapi.yml
- filename: dcssquared-com-catalog-api-openapi.yml
  format: yaml
  label: Dunn Creative Services Catalog API
  slug: dcssquared-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dcssquared-com/openapi/dcssquared-com-catalog-api-openapi.yml
- filename: dcssquared-com-health-api-openapi.yml
  format: yaml
  label: Dunn Creative Services Health API
  slug: dcssquared-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dcssquared-com/openapi/dcssquared-com-health-api-openapi.yml
- filename: dcssquared-com-intake-api-openapi.yml
  format: yaml
  label: Dunn Creative Services Intake API
  slug: dcssquared-com-intake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dcssquared-com/openapi/dcssquared-com-intake-api-openapi.yml
- filename: dcssquared-com-mcp-api-openapi.yml
  format: yaml
  label: Dunn Creative Services MCP API
  slug: dcssquared-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dcssquared-com/openapi/dcssquared-com-mcp-api-openapi.yml
- filename: dcssquared-com-x402-api-openapi.yml
  format: yaml
  label: Dunn Creative Services X402 API
  slug: dcssquared-com-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dcssquared-com/openapi/dcssquared-com-x402-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: dcssquared.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 12 02:01:52 2027 GMT
  host: dcssquared.com
  hsts: false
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
name: Dunn Creative Services Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dunn Creative Services, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Dunn Creative Services
provider_slug: dcssquared-com
slug: dcssquared-com-domain-security
source_filename: dcssquared-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dcssquared.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 02:01:52 2027 GMT\n  hsts: false\ndomains:\n- domain: dcssquared.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dcssquared-com/security/dcssquared-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Systems Engineering
- Formal Verification
- Lean 4
- GPU
- Machine Learning
- MCP
- A2A
- x402
- Audit
---
