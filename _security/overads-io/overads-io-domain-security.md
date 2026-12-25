---
api_specs:
- filename: overads-io-public-api-mcp-api-openapi.yml
  format: yaml
  label: overads Public API MCP API
  slug: overads-io-public-api-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overads-io/openapi/overads-io-public-api-mcp-api-openapi.yml
- filename: overads-io-public-api-v1-api-openapi.yml
  format: yaml
  label: overads Public API V1 API
  slug: overads-io-public-api-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/overads-io/openapi/overads-io-public-api-v1-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: overads.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
hosts:
- cert_expires: Feb 25 21:00:10 2027 GMT
  host: overads.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: overads Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for overads, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: overads
provider_slug: overads-io
slug: overads-io-domain-security
source_filename: overads-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: overads.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 21:00:10 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: overads.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/overads-io/security/overads-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Marketing Automation
- Social Media
- Advertising
- AI Agents
- Sales Outreach
- MCP
---
