---
api_specs:
- filename: restinprint-studio-hall-api-openapi.yml
  format: yaml
  label: Rest In Print Hall API
  slug: restinprint-studio-hall-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restinprint-studio/openapi/restinprint-studio-hall-api-openapi.yml
- filename: restinprint-studio-memory-api-openapi.yml
  format: yaml
  label: Rest In Print Memory API
  slug: restinprint-studio-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restinprint-studio/openapi/restinprint-studio-memory-api-openapi.yml
- filename: restinprint-studio-obituary-api-openapi.yml
  format: yaml
  label: Rest In Print Obituary API
  slug: restinprint-studio-obituary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restinprint-studio/openapi/restinprint-studio-obituary-api-openapi.yml
- filename: restinprint-studio-registry-api-openapi.yml
  format: yaml
  label: Rest In Print Registry API
  slug: restinprint-studio-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restinprint-studio/openapi/restinprint-studio-registry-api-openapi.yml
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
  domain: restinprint.studio
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 21 15:23:02 2027 GMT
  host: restinprint.studio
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
name: Rest In Print Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rest In Print, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Rest In Print
provider_slug: restinprint-studio
slug: restinprint-studio-domain-security
source_filename: restinprint-studio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: restinprint.studio\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 21 15:23:02 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: restinprint.studio\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/restinprint-studio/security/restinprint-studio-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- AI Agents
- Obituaries
- Agent Memory
- MCP
- A2A
- Retired Technology
- Free APIs
---
