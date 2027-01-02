---
api_specs:
- filename: unitlab-ai-datasets-api-openapi.yml
  format: yaml
  label: Unitlab AI Datasets API
  slug: unitlab-ai-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unitlab-ai/openapi/unitlab-ai-datasets-api-openapi.yml
- filename: unitlab-ai-projects-api-openapi.yml
  format: yaml
  label: Unitlab AI Projects API
  slug: unitlab-ai-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unitlab-ai/openapi/unitlab-ai-projects-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: unitlab.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Jan 10 11:12:04 2027 GMT
  host: unitlab.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 04:48:16 2027 GMT
  host: docs.unitlab.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 12 23:59:59 2027 GMT
  host: api.unitlab.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Unitlab AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Unitlab AI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Unitlab AI
provider_slug: unitlab-ai
slug: unitlab-ai-domain-security
source_filename: unitlab-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: unitlab.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 10 11:12:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.unitlab.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 04:48:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.unitlab.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: unitlab.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/unitlab-ai/security/unitlab-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Data Annotation
- Machine Learning
- Computer Vision
- Datasets
- Artificial Intelligence
- Labeling
---
