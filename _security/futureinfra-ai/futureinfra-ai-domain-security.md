---
api_specs:
- filename: futureinfra-ai-openapi-generated.yml
  format: yaml
  label: FutureInfra API
  slug: futureinfra-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/futureinfra-ai/openapi/_ae-authored/futureinfra-ai-openapi-generated.yml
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
  domain: futureinfra.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 11 16:16:06 2027 GMT
  host: futureinfra.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.futureinfra.ai
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: FutureInfra Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FutureInfra, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: FutureInfra
provider_slug: futureinfra-ai
slug: futureinfra-ai-domain-security
source_filename: futureinfra-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: futureinfra.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 16:16:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.futureinfra.ai\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: futureinfra.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/futureinfra-ai/security/futureinfra-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Cloud
- Infrastructure
- Artificial Intelligence
- Korean
- Platform
---
