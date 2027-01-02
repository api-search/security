---
api_specs:
- filename: quickcasa-ai-openapi-generated.yml
  format: yaml
  label: QuickCasa API
  slug: quickcasa-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quickcasa-ai/openapi/_ae-authored/quickcasa-ai-openapi-generated.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: quickcasa.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Mar  5 20:19:49 2027 GMT
  host: quickcasa.ai
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 20:19:49 2027 GMT
  host: developer.quickcasa.ai
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 20:57:09 2027 GMT
  host: api.quickcasa.ai
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: QuickCasa Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for QuickCasa, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: QuickCasa
provider_slug: quickcasa-ai
slug: quickcasa-ai-domain-security
source_filename: quickcasa-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: quickcasa.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 20:19:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\n- host: developer.quickcasa.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 20:19:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\n- host: api.quickcasa.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 20:57:09 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: quickcasa.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - atlassian\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quickcasa-ai/security/quickcasa-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Real Estate
- Artificial Intelligence
- Leasing
- Property Management
- Software-as-a-Service
---
