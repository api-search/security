---
api_specs:
- filename: coincheck-private-api-openapi.yml
  format: yaml
  label: Coincheck Private API
  slug: coincheck-private-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coincheck/openapi/coincheck-private-api-openapi.yml
- filename: coincheck-public-api-openapi.yml
  format: yaml
  label: Coincheck Public API
  slug: coincheck-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coincheck/openapi/coincheck-public-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: coincheck.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - facebook
  - globalsign
  - google
  - microsoft
  - miro
  - openai
hosts:
- host: coincheck.com
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Coincheck Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Coincheck, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Coincheck
provider_slug: coincheck
slug: coincheck-domain-security
source_filename: coincheck-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: coincheck.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: coincheck.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - globalsign\n  - google\n  - microsoft\n  - miro\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/coincheck/security/coincheck-domain-security.yml
summary_line: DMARC
tags:
- Company
- Cryptocurrency
- Exchange
- Trading
- Japan
---
