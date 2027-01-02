---
api_specs:
- filename: costheta-dev-dada-api-openapi.yml
  format: yaml
  label: costheta Dada API
  slug: costheta-dev-dada-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costheta-dev/openapi/costheta-dev-dada-api-openapi.yml
- filename: costheta-dev-fastapi-api-openapi.yml
  format: yaml
  label: costheta Fast API
  slug: costheta-dev-fastapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costheta-dev/openapi/costheta-dev-fastapi-api-openapi.yml
- filename: costheta-dev-federation-api-openapi.yml
  format: yaml
  label: costheta Federation API
  slug: costheta-dev-federation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costheta-dev/openapi/costheta-dev-federation-api-openapi.yml
- filename: costheta-dev-keys-api-openapi.yml
  format: yaml
  label: costheta Keys API
  slug: costheta-dev-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costheta-dev/openapi/costheta-dev-keys-api-openapi.yml
- filename: costheta-dev-llms-txt-api-openapi.yml
  format: yaml
  label: costheta Llms.txt API
  slug: costheta-dev-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costheta-dev/openapi/costheta-dev-llms-txt-api-openapi.yml
- filename: costheta-dev-mcp-api-openapi.yml
  format: yaml
  label: costheta MCP API
  slug: costheta-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costheta-dev/openapi/costheta-dev-mcp-api-openapi.yml
- filename: costheta-dev-muon-api-openapi.yml
  format: yaml
  label: costheta Muon API
  slug: costheta-dev-muon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costheta-dev/openapi/costheta-dev-muon-api-openapi.yml
- filename: costheta-dev-pulse-api-openapi.yml
  format: yaml
  label: costheta Pulse API
  slug: costheta-dev-pulse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costheta-dev/openapi/costheta-dev-pulse-api-openapi.yml
- filename: costheta-dev-state-api-openapi.yml
  format: yaml
  label: costheta State API
  slug: costheta-dev-state-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costheta-dev/openapi/costheta-dev-state-api-openapi.yml
- filename: costheta-dev-stream-api-openapi.yml
  format: yaml
  label: costheta Stream API
  slug: costheta-dev-stream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costheta-dev/openapi/costheta-dev-stream-api-openapi.yml
- filename: costheta-dev-support-js-api-openapi.yml
  format: yaml
  label: costheta Support.js API
  slug: costheta-dev-support-js-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costheta-dev/openapi/costheta-dev-support-js-api-openapi.yml
- filename: costheta-dev-v-api-openapi.yml
  format: yaml
  label: costheta V API
  slug: costheta-dev-v-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costheta-dev/openapi/costheta-dev-v-api-openapi.yml
- filename: costheta-dev-why-api-openapi.yml
  format: yaml
  label: costheta Why API
  slug: costheta-dev-why-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costheta-dev/openapi/costheta-dev-why-api-openapi.yml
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
  domain: costheta.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 28 05:45:53 2027 GMT
  host: costheta.dev
  hsts: null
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
name: costheta Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for costheta, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: costheta
provider_slug: costheta-dev
slug: costheta-dev-domain-security
source_filename: costheta-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: costheta.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 05:45:53 2027 GMT\n  hsts: null\ndomains:\n- domain: costheta.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/costheta-dev/security/costheta-dev-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Randomness
- Verifiable Randomness
- Cryptography
- Post-Quantum Cryptography
- AI Agents
- MCP
- x402
---
