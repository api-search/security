---
api_specs:
- filename: zeroheight-pages-api-openapi.yml
  format: yaml
  label: Zeroheight Pages API
  slug: zeroheight-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeroheight/openapi/zeroheight-pages-api-openapi.yml
- filename: zeroheight-styleguides-api-openapi.yml
  format: yaml
  label: Zeroheight Styleguides API
  slug: zeroheight-styleguides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeroheight/openapi/zeroheight-styleguides-api-openapi.yml
- filename: zeroheight-tokens-api-openapi.yml
  format: yaml
  label: Zeroheight Tokens API
  slug: zeroheight-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeroheight/openapi/zeroheight-tokens-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: zeroheight.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Feb 21 16:18:37 2027 GMT
  host: zeroheight.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 17 09:04:45 2027 GMT
  host: developers.zeroheight.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 18 23:45:36 2027 GMT
  host: help.zeroheight.com
  hsts: true
  hsts_max_age: 259200
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Zeroheight Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zeroheight, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Zeroheight
provider_slug: zeroheight
slug: zeroheight-domain-security
source_filename: zeroheight-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zeroheight.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 16:18:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.zeroheight.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 09:04:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: help.zeroheight.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 23:45:36 2027 GMT\n  hsts: true\n  hsts_max_age: 259200\ndomains:\n- domain: zeroheight.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zeroheight/security/zeroheight-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Design Systems
- Design Tokens
- Documentation
- MCP
- Agent Readiness
- Developer Tools
- Design
- Figma
- Storybook
- Design Operations
---
