---
api_specs:
- filename: jurnie-io-meetings-api-openapi.yml
  format: yaml
  label: Jurnie Meetings API
  slug: jurnie-io-meetings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jurnie-io/openapi/jurnie-io-meetings-api-openapi.yml
- filename: jurnie-io-memory-api-openapi.yml
  format: yaml
  label: Jurnie Memory API
  slug: jurnie-io-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jurnie-io/openapi/jurnie-io-memory-api-openapi.yml
- filename: jurnie-io-teamspaces-api-openapi.yml
  format: yaml
  label: Jurnie Teamspaces API
  slug: jurnie-io-teamspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jurnie-io/openapi/jurnie-io-teamspaces-api-openapi.yml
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
  domain: jurnie.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jun 15 13:45:18 2027 GMT
  host: jurnie.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Jurnie Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Jurnie, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Jurnie
provider_slug: jurnie-io
slug: jurnie-io-domain-security
source_filename: jurnie-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: jurnie.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 15 13:45:18 2027 GMT\n  hsts: false\ndomains:\n- domain: jurnie.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jurnie-io/security/jurnie-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Meetings
- Meeting Notes
- Transcription
- Artificial Intelligence
- AI Agents
- MCP
- Productivity
- CRM
---
