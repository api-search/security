---
api_specs:
- filename: mem-coreapi-service-info-api-openapi.yml
  format: yaml
  label: Mem CoreApi__service-info API
  slug: mem-coreapi-service-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mem/openapi/mem-coreapi-service-info-api-openapi.yml
- filename: mem-external-api-openapi.yml
  format: yaml
  label: Mem External API
  slug: mem-external-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mem/openapi/mem-external-api-openapi.yml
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
  domain: mem.ai
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Mar 16 10:42:26 2027 GMT
  host: www.mem.ai
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 15 08:28:13 2027 GMT
  host: docs.mem.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 23:04:40 2027 GMT
  host: api.mem.ai
  hsts: null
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
name: Mem Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mem, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Mem
provider_slug: mem
slug: mem-domain-security
source_filename: mem-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mem.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 10:42:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\n- host: docs.mem.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 08:28:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.mem.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 23:04:40 2027 GMT\n  hsts: null\ndomains:\n- domain: mem.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mem/security/mem-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Notes
- Knowledge Management
- Productivity
- Artificial Intelligence
- Note Taking
- Search
- MCP
- Agents
- Meetings
---
