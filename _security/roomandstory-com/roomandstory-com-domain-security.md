---
api_specs:
- filename: roomandstory-com-agents-api-openapi.yml
  format: yaml
  label: Room & Story Agents API
  slug: roomandstory-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roomandstory-com/openapi/roomandstory-com-agents-api-openapi.yml
- filename: roomandstory-com-mcp-api-openapi.yml
  format: yaml
  label: Room & Story MCP API
  slug: roomandstory-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roomandstory-com/openapi/roomandstory-com-mcp-api-openapi.yml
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
  domain: roomandstory.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  7 18:00:29 2027 GMT
  host: roomandstory.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Room & Story Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Room & Story, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Room & Story
provider_slug: roomandstory-com
slug: roomandstory-com-domain-security
source_filename: roomandstory-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: roomandstory.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 18:00:29 2027 GMT\n  hsts: false\ndomains:\n- domain: roomandstory.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/roomandstory-com/security/roomandstory-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Artificial Intelligence
- Virtual Staging
- Real Estate
- Interior Design
- Software-as-a-Service
---
