---
api_specs:
- filename: seekapi-ai-china-supply-check-api-openapi.yml
  format: yaml
  label: SeekAPI Technology Limited China Supply Check API
  slug: seekapi-ai-china-supply-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seekapi-ai/openapi/seekapi-ai-china-supply-check-api-openapi.yml
- filename: seekapi-ai-for-agents-api-openapi.yml
  format: yaml
  label: SeekAPI Technology Limited For Agents API
  slug: seekapi-ai-for-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seekapi-ai/openapi/seekapi-ai-for-agents-api-openapi.yml
- filename: seekapi-ai-well-known-api-openapi.yml
  format: yaml
  label: SeekAPI Technology Limited .well Known API
  slug: seekapi-ai-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seekapi-ai/openapi/seekapi-ai-well-known-api-openapi.yml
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
  domain: seekapi.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 23 00:19:33 2027 GMT
  host: seekapi.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SeekAPI Technology Limited Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SeekAPI Technology Limited, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: SeekAPI Technology Limited
provider_slug: seekapi-ai
slug: seekapi-ai-domain-security
source_filename: seekapi-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: seekapi.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 00:19:33 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: seekapi.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/seekapi-ai/security/seekapi-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Procurement
- China
- Artificial Intelligence
- Supply Chain
---
