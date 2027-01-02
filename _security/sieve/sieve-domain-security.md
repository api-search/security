---
api_specs:
- filename: sieve-functions-api-openapi.yml
  format: yaml
  label: Sieve Functions API
  slug: sieve-functions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sieve/openapi/sieve-functions-api-openapi.yml
- filename: sieve-jobs-api-openapi.yml
  format: yaml
  label: Sieve Jobs API
  slug: sieve-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sieve/openapi/sieve-jobs-api-openapi.yml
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
  domain: sievedata.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - notion
  - openai
  - slack
hosts:
- cert_expires: Feb  3 20:20:53 2027 GMT
  host: www.sievedata.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: docs.sievedata.com
  https: false
  https_record:
    present: false
- host: mango.sievedata.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sieve Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sieve, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Sieve
provider_slug: sieve
slug: sieve-domain-security
source_filename: sieve-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sievedata.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 20:20:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.sievedata.com\n  https_record:\n    present: false\n  https: false\n- host: mango.sievedata.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: sievedata.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - notion\n  - openai\n  - slack\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sieve/security/sieve-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Video
- Audio
- Media Processing
- Async Jobs
---
