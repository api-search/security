---
api_specs:
- filename: hirelayer-hirelayer-api-api-openapi.yml
  format: yaml
  label: HireLayer HireLayer API
  slug: hirelayer-hirelayer-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hirelayer/openapi/hirelayer-hirelayer-api-api-openapi.yml
- filename: hirelayer-jobs-api-openapi.yml
  format: yaml
  label: HireLayer Jobs API
  slug: hirelayer-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hirelayer/openapi/hirelayer-jobs-api-openapi.yml
- filename: hirelayer-matching-api-openapi.yml
  format: yaml
  label: HireLayer Matching API
  slug: hirelayer-matching-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hirelayer/openapi/hirelayer-matching-api-openapi.yml
- filename: hirelayer-parser-api-openapi.yml
  format: yaml
  label: HireLayer Parser API
  slug: hirelayer-parser-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hirelayer/openapi/hirelayer-parser-api-openapi.yml
- filename: hirelayer-skills-api-openapi.yml
  format: yaml
  label: HireLayer Skills API
  slug: hirelayer-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hirelayer/openapi/hirelayer-skills-api-openapi.yml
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
  domain: hirelayer.co
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 16:45:34 2027 GMT
  host: hirelayer.co
  hsts: true
  hsts_max_age: 31536000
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
name: HireLayer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HireLayer, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: HireLayer
provider_slug: hirelayer
slug: hirelayer-domain-security
source_filename: hirelayer-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hirelayer.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 16:45:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: hirelayer.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hirelayer/security/hirelayer-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Recruiting
- Resume Parsing
- Candidate Matching
---
