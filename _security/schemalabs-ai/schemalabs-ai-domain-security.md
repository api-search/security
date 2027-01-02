---
api_specs:
- filename: schemalabs-ai-openapi-generated.yml
  format: yaml
  label: SchemaLabs API
  slug: schemalabs-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schemalabs-ai/openapi/_ae-authored/schemalabs-ai-openapi-generated.yml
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
  domain: schemalabs.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 20 07:19:13 2027 GMT
  host: schemalabs.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 25 20:44:47 2027 GMT
  host: docs.schemalabs.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 09:19:53 2027 GMT
  host: api.schemalabs.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SchemaLabs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SchemaLabs, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SchemaLabs
provider_slug: schemalabs-ai
slug: schemalabs-ai-domain-security
source_filename: schemalabs-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: schemalabs.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 07:19:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.schemalabs.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 20:44:47 2027 GMT\n  hsts: false\n- host: api.schemalabs.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 09:19:53 2027 GMT\n  hsts: null\ndomains:\n- domain: schemalabs.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/schemalabs-ai/security/schemalabs-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Data
- Platform
- Machine Learning
- Structured Data
- Company
---
