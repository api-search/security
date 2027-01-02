---
api_specs:
- filename: serviceagent-ai-openapi-generated.yml
  format: yaml
  label: ServiceAgent API
  slug: serviceagent-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serviceagent-ai/openapi/_ae-authored/serviceagent-ai-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      - http/1.1
      target: serviceagent.ai
    published: true
  dnssec: true
  dnssec_validated: true
  domain: serviceagent.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb 14 19:09:34 2027 GMT
  host: serviceagent.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 00:10:27 2027 GMT
  host: docs.serviceagent.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 15:12:20 2027 GMT
  host: process.serviceagent.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ServiceAgent Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ServiceAgent, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: ServiceAgent
provider_slug: serviceagent-ai
slug: serviceagent-ai-domain-security
source_filename: serviceagent-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: serviceagent.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 19:09:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.serviceagent.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 00:10:27 2027 GMT\n  hsts: false\n- host: process.serviceagent.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 15:12:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: serviceagent.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n\
  \    index:\n    - target: serviceagent.ai\n      alpn:\n      - h2\n      - http/1.1\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/serviceagent-ai/security/serviceagent-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Home Services
- Automation
- Software-as-a-Service
- Service Management
---
