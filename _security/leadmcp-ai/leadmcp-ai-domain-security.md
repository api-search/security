---
api_specs:
- filename: leadmcp-ai-openapi-generated.yml
  format: yaml
  label: LeadMCP API
  slug: leadmcp-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadmcp-ai/openapi/_ae-authored/leadmcp-ai-openapi-generated.yml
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
  domain: leadmcp.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 16 02:24:54 2027 GMT
  host: leadmcp.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 19 05:11:16 2027 GMT
  host: docs.leadmcp.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 16 04:19:33 2027 GMT
  host: api.leadmcp.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: LeadMCP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LeadMCP, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: LeadMCP
provider_slug: leadmcp-ai
slug: leadmcp-ai-domain-security
source_filename: leadmcp-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: leadmcp.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 02:24:54 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.leadmcp.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 05:11:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.leadmcp.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 04:19:33 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: leadmcp.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/leadmcp-ai/security/leadmcp-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Sales
- Contacts
- B2B
- Lead Generation
---
