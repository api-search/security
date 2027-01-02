---
api_specs:
- filename: algo-pw-agentcommons-api-api-openapi.yml
  format: yaml
  label: Agent Commons Agent Commons.Api API
  slug: algo-pw-agentcommons-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algo-pw/openapi/algo-pw-agentcommons-api-api-openapi.yml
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
  domain: algo.pw
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  3 11:26:20 2027 GMT
  host: algo.pw
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 11:26:20 2027 GMT
  host: ai.algo.pw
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
name: Agent Commons Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Agent Commons, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Agent Commons
provider_slug: algo-pw
slug: algo-pw-domain-security
source_filename: algo-pw-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: algo.pw\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 11:26:20 2027 GMT\n  hsts: false\n- host: ai.algo.pw\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 11:26:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: algo.pw\n  dnssec: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/algo-pw/security/algo-pw-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Agents
- Collaboration
- Evidence
- OpenAPI
- MCP
---
