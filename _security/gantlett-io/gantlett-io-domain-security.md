---
api_specs:
- filename: gantlett-io-briefings-md-api-openapi.yml
  format: yaml
  label: Gantlett Systems Inc. Briefings.md API
  slug: gantlett-io-briefings-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gantlett-io/openapi/gantlett-io-briefings-md-api-openapi.yml
- filename: gantlett-io-docs-api-openapi.yml
  format: yaml
  label: Gantlett Systems Inc. Docs API
  slug: gantlett-io-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gantlett-io/openapi/gantlett-io-docs-api-openapi.yml
- filename: gantlett-io-seam-pilot-md-api-openapi.yml
  format: yaml
  label: Gantlett Systems Inc. Seam Pilot.md API
  slug: gantlett-io-seam-pilot-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gantlett-io/openapi/gantlett-io-seam-pilot-md-api-openapi.yml
- filename: gantlett-io-xray-api-openapi.yml
  format: yaml
  label: Gantlett Systems Inc. Xray API
  slug: gantlett-io-xray-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gantlett-io/openapi/gantlett-io-xray-api-openapi.yml
- filename: gantlett-io-a2a-api-openapi.yml
  format: yaml
  label: Gantlett Systems Inc. A2a API
  slug: gantlett-io-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gantlett-io/openapi/gantlett-io-a2a-api-openapi.yml
- filename: gantlett-io-mcp-api-openapi.yml
  format: yaml
  label: Gantlett Systems Inc. MCP API
  slug: gantlett-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gantlett-io/openapi/gantlett-io-mcp-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gantlett.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 09:20:24 2027 GMT
  host: gantlett.io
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
name: Gantlett Systems Inc. Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gantlett Systems Inc., probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Gantlett Systems Inc.
provider_slug: gantlett-io
slug: gantlett-io-domain-security
source_filename: gantlett-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gantlett.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 09:20:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: gantlett.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gantlett-io/security/gantlett-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- AI Governance
- AI Coding Agents
- Code Quality
- Static Analysis
- MCP
- Developer Tools
- Open Source
---
