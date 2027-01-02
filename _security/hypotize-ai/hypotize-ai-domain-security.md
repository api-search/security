---
api_specs:
- filename: hypotize-ai-comments-api-openapi.yml
  format: yaml
  label: Hypotize Comments API
  slug: hypotize-ai-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypotize-ai/openapi/hypotize-ai-comments-api-openapi.yml
- filename: hypotize-ai-experiments-api-openapi.yml
  format: yaml
  label: Hypotize Experiments API
  slug: hypotize-ai-experiments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypotize-ai/openapi/hypotize-ai-experiments-api-openapi.yml
- filename: hypotize-ai-learnings-api-openapi.yml
  format: yaml
  label: Hypotize Learnings API
  slug: hypotize-ai-learnings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypotize-ai/openapi/hypotize-ai-learnings-api-openapi.yml
- filename: hypotize-ai-projects-api-openapi.yml
  format: yaml
  label: Hypotize Projects API
  slug: hypotize-ai-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hypotize-ai/openapi/hypotize-ai-projects-api-openapi.yml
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
  domain: hypotize.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 25 23:26:05 2027 GMT
  host: hypotize.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 23 12:47:44 2027 GMT
  host: api.hypotize.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Hypotize Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hypotize, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Hypotize
provider_slug: hypotize-ai
slug: hypotize-ai-domain-security
source_filename: hypotize-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hypotize.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 23:26:05 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.hypotize.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 12:47:44 2027 GMT\n  hsts: null\ndomains:\n- domain: hypotize.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hypotize-ai/security/hypotize-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Growth
- Artificial Intelligence
- Automation
- Experimentation
- Platform
- Company
---
