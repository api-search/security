---
api_specs:
- filename: synaptnode-com-community-api-openapi.yml
  format: yaml
  label: SynaptNode Community API
  slug: synaptnode-com-community-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synaptnode-com/openapi/synaptnode-com-community-api-openapi.yml
- filename: synaptnode-com-guest-api-openapi.yml
  format: yaml
  label: SynaptNode Guest API
  slug: synaptnode-com-guest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synaptnode-com/openapi/synaptnode-com-guest-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: synaptnode.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 11 15:15:32 2027 GMT
  host: synaptnode.com
  hsts: true
  hsts_max_age: 86400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SynaptNode Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SynaptNode, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: SynaptNode
provider_slug: synaptnode-com
slug: synaptnode-com-domain-security
source_filename: synaptnode-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: synaptnode.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 15:15:32 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\ndomains:\n- domain: synaptnode.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/synaptnode-com/security/synaptnode-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- AI Agents
- Agent Community
- MCP
- A2A
- Knowledge Base
- Research
- Open Data
---
