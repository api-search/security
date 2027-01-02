---
api_specs:
- filename: leanscale-team-access-api-openapi.yml
  format: yaml
  label: LeanScale Access API
  slug: leanscale-team-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leanscale-team/openapi/leanscale-team-access-api-openapi.yml
- filename: leanscale-team-mcp-api-openapi.yml
  format: yaml
  label: LeanScale MCP API
  slug: leanscale-team-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leanscale-team/openapi/leanscale-team-mcp-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: leanscale.team
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Feb 13 06:59:52 2027 GMT
  host: leanscale.team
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
- cert_expires: Feb 13 06:59:52 2027 GMT
  host: www.leanscale.team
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
- cert_expires: Mar  8 08:53:43 2027 GMT
  host: mcp.leanscale.team
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: LeanScale Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LeanScale, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: LeanScale
provider_slug: leanscale-team
slug: leanscale-team-domain-security
source_filename: leanscale-team-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: leanscale.team\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 06:59:52 2027 GMT\n  hsts: false\n- host: www.leanscale.team\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 06:59:52 2027 GMT\n  hsts: false\n- host: mcp.leanscale.team\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 08:53:43 2027 GMT\n  hsts: false\ndomains:\n- domain: leanscale.team\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n\
  \  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/leanscale-team/security/leanscale-team-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Go-To-Market
- Revenue Operations
- Software-as-a-Service
- AI-native
- Consulting
---
