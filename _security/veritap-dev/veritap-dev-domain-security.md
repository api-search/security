---
api_specs:
- filename: veritap-dev-e2e-api-openapi.yml
  format: yaml
  label: Veritap E2e API
  slug: veritap-dev-e2e-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veritap-dev/openapi/veritap-dev-e2e-api-openapi.yml
- filename: veritap-dev-health-api-openapi.yml
  format: yaml
  label: Veritap Health API
  slug: veritap-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veritap-dev/openapi/veritap-dev-health-api-openapi.yml
- filename: veritap-dev-mailbox-api-openapi.yml
  format: yaml
  label: Veritap Mailbox API
  slug: veritap-dev-mailbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veritap-dev/openapi/veritap-dev-mailbox-api-openapi.yml
- filename: veritap-dev-mcp-api-openapi.yml
  format: yaml
  label: Veritap MCP API
  slug: veritap-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veritap-dev/openapi/veritap-dev-mcp-api-openapi.yml
- filename: veritap-dev-storage-api-openapi.yml
  format: yaml
  label: Veritap Storage API
  slug: veritap-dev-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veritap-dev/openapi/veritap-dev-storage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: veritap.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 11 21:08:29 2027 GMT
  host: veritap.dev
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
name: Veritap Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Veritap, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Veritap
provider_slug: veritap-dev
slug: veritap-dev-domain-security
source_filename: veritap-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: veritap.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 21:08:29 2027 GMT\n  hsts: false\ndomains:\n- domain: veritap.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/veritap-dev/security/veritap-dev-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- MCP
- AI Agents
- Verification
- Agent Memory
- x402
- Payments
- Open Source
---
