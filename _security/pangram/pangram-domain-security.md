---
api_specs:
- filename: pangram-pangram-file-upload-api-api-openapi.yml
  format: yaml
  label: Pangram Pangram File Upload API
  slug: pangram-pangram-file-upload-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pangram/openapi/pangram-pangram-file-upload-api-api-openapi.yml
- filename: pangram-video-tasks-api-openapi.yml
  format: yaml
  label: Pangram Video tasks API
  slug: pangram-video-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pangram/openapi/pangram-video-tasks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-20'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pangram.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - openai
hosts:
- cert_expires: May  1 12:54:16 2027 GMT
  host: pangram.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Pangram Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pangram, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Pangram
provider_slug: pangram
slug: pangram-domain-security
source_filename: pangram-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pangram.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  1 12:54:16 2027 GMT\n  hsts: false\ndomains:\n- domain: pangram.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pangram/security/pangram-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- AI Detection
- Artificial Intelligence
- Content Authenticity
- Education
- Machine Learning
- REST API
---
