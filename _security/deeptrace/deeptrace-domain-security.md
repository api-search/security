---
api_specs:
- filename: deeptrace-chat-api-openapi.yml
  format: yaml
  label: Deeptrace Chat API
  slug: deeptrace-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deeptrace/openapi/deeptrace-chat-api-openapi.yml
- filename: deeptrace-investigations-api-openapi.yml
  format: yaml
  label: Deeptrace Investigations API
  slug: deeptrace-investigations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deeptrace/openapi/deeptrace-investigations-api-openapi.yml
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
  domain: deeptrace.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  5 00:48:19 2027 GMT
  host: deeptrace.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 19:11:32 2027 GMT
  host: docs.deeptrace.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.deeptrace.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Deeptrace Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Deeptrace, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Deeptrace
provider_slug: deeptrace
slug: deeptrace-domain-security
source_filename: deeptrace-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: deeptrace.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 00:48:19 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.deeptrace.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 19:11:32 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.deeptrace.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: deeptrace.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/deeptrace/security/deeptrace-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- AIOps
- Site Reliability Engineering
- Observability
- Incident Management
- Root Cause Analysis
- Monitoring
- DevOps
- AI Agents
---
