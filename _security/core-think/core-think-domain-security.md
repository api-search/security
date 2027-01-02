---
api_specs:
- filename: core-think-openapi-generated.yml
  format: yaml
  label: Core Think API
  slug: core-think-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/core-think/openapi/_ae-authored/core-think-openapi-generated.yml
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
  domain: corethink.ai
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 16:50:10 2027 GMT
  host: corethink.ai
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 08:28:43 2027 GMT
  host: developer.corethink.ai
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  9 19:39:39 2027 GMT
  host: api.corethink.ai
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
name: Core Think Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Core Think, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Core Think
provider_slug: core-think
slug: core-think-domain-security
source_filename: core-think-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: corethink.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 16:50:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\n- host: developer.corethink.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 08:28:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\n- host: api.corethink.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 19:39:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: corethink.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/core-think/security/core-think-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Neurosymbolic
- Platform
- Machine Learning
---
