---
api_specs:
- filename: trytaskin-ai-discovery-api-openapi.yml
  format: yaml
  label: Taskin Discovery API
  slug: trytaskin-ai-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trytaskin-ai/openapi/trytaskin-ai-discovery-api-openapi.yml
- filename: trytaskin-ai-tasks-api-openapi.yml
  format: yaml
  label: Taskin Tasks API
  slug: trytaskin-ai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trytaskin-ai/openapi/trytaskin-ai-tasks-api-openapi.yml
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
  domain: trytaskin.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 19 09:55:43 2027 GMT
  host: trytaskin.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Taskin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Taskin, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Taskin
provider_slug: trytaskin-ai
slug: trytaskin-ai-domain-security
source_filename: trytaskin-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: trytaskin.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 09:55:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: trytaskin.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trytaskin-ai/security/trytaskin-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Marketplace
- Artificial Intelligence
- Human-in-the-loop
- Automation
- Task Management
---
