---
api_specs:
- filename: elastix-health-api-openapi.yml
  format: yaml
  label: Elastix Health API
  slug: elastix-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elastix/openapi/elastix-health-api-openapi.yml
- filename: elastix-models-api-openapi.yml
  format: yaml
  label: Elastix Models API
  slug: elastix-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elastix/openapi/elastix-models-api-openapi.yml
- filename: elastix-chat-completions-api-openapi.yml
  format: yaml
  label: Elastix Chat Completions API
  slug: elastix-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elastix/openapi/elastix-chat-completions-api-openapi.yml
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
  domain: elastix.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Jan 17 19:42:56 2027 GMT
  host: www.elastix.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 03:05:03 2027 GMT
  host: api.elastix.ai
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Elastix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Elastix, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Elastix
provider_slug: elastix
slug: elastix-domain-security
source_filename: elastix-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.elastix.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 19:42:56 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.elastix.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 03:05:03 2027 GMT\n  hsts: null\ndomains:\n- domain: elastix.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/elastix/security/elastix-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
