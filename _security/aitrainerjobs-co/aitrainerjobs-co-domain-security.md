---
api_specs:
- filename: aitrainerjobs-co-categories-api-openapi.yml
  format: yaml
  label: AI Trainer Jobs Categories API
  slug: aitrainerjobs-co-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aitrainerjobs-co/openapi/aitrainerjobs-co-categories-api-openapi.yml
- filename: aitrainerjobs-co-jobs-api-openapi.yml
  format: yaml
  label: AI Trainer Jobs Jobs API
  slug: aitrainerjobs-co-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aitrainerjobs-co/openapi/aitrainerjobs-co-jobs-api-openapi.yml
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
  domain: aitrainerjobs.co
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 12:41:31 2027 GMT
  host: aitrainerjobs.co
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AI Trainer Jobs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AI Trainer Jobs, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: AI Trainer Jobs
provider_slug: aitrainerjobs-co
slug: aitrainerjobs-co-domain-security
source_filename: aitrainerjobs-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aitrainerjobs.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 12:41:31 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: aitrainerjobs.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aitrainerjobs-co/security/aitrainerjobs-co-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- Training
- Job
- Remote
- Marketplace
---
