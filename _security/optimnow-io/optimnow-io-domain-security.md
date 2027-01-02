---
api_specs:
- filename: optimnow-io-llm-models-api-openapi.yml
  format: yaml
  label: optimnow-io Llm Models API
  slug: optimnow-io-llm-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optimnow-io/openapi/optimnow-io-llm-models-api-openapi.yml
- filename: optimnow-io-pricing-api-openapi.yml
  format: yaml
  label: optimnow-io Pricing API
  slug: optimnow-io-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optimnow-io/openapi/optimnow-io-pricing-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: optimnow.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Jan 15 23:14:18 2027 GMT
  host: optimnow.io
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 15 03:19:38 2027 GMT
  host: optimtoken.optimnow.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: optimnow-io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for optimnow-io, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: optimnow-io
provider_slug: optimnow-io
slug: optimnow-io-domain-security
source_filename: optimnow-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: optimnow.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 23:14:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: optimtoken.optimnow.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 03:19:38 2027 GMT\n  hsts: null\ndomains:\n- domain: optimnow.io\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/optimnow-io/security/optimnow-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- FinOps
- Cloud Optimization
- Artificial Intelligence
- Sustainability
---
