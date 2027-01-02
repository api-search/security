---
api_specs:
- filename: biodock-analysis-jobs-api-openapi.yml
  format: yaml
  label: Biodock Analysis Jobs API
  slug: biodock-analysis-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/biodock/openapi/biodock-analysis-jobs-api-openapi.yml
- filename: biodock-auth-api-openapi.yml
  format: yaml
  label: Biodock Auth API
  slug: biodock-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/biodock/openapi/biodock-auth-api-openapi.yml
- filename: biodock-files-api-openapi.yml
  format: yaml
  label: Biodock Files API
  slug: biodock-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/biodock/openapi/biodock-files-api-openapi.yml
- filename: biodock-pipelines-api-openapi.yml
  format: yaml
  label: Biodock Pipelines API
  slug: biodock-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/biodock/openapi/biodock-pipelines-api-openapi.yml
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
  domain: biodock.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 20:37:54 2027 GMT
  host: www.biodock.ai
  hsts: false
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
- cert_expires: Feb 24 21:47:41 2027 GMT
  host: docs.biodock.ai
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
- cert_expires: Feb  2 20:01:07 2027 GMT
  host: app.biodock.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Biodock Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Biodock, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Biodock
provider_slug: biodock
slug: biodock-domain-security
source_filename: biodock-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.biodock.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 20:37:54 2027 GMT\n  hsts: false\n- host: docs.biodock.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 21:47:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.biodock.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 20:01:07 2027 GMT\n  hsts: false\ndomains:\n- domain: biodock.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/biodock/security/biodock-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Machine Learning
- Image Analysis
- Microscopy
- Life Sciences
- Biotechnology
- Computer Vision
- Cell Analysis
- Research
---
