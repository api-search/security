---
api_specs:
- filename: mrkeyword-io-account-api-openapi.yml
  format: yaml
  label: MrKeyword Account API
  slug: mrkeyword-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mrkeyword-io/openapi/mrkeyword-io-account-api-openapi.yml
- filename: mrkeyword-io-backlinks-api-openapi.yml
  format: yaml
  label: MrKeyword Backlinks API
  slug: mrkeyword-io-backlinks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mrkeyword-io/openapi/mrkeyword-io-backlinks-api-openapi.yml
- filename: mrkeyword-io-domains-api-openapi.yml
  format: yaml
  label: MrKeyword Domains API
  slug: mrkeyword-io-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mrkeyword-io/openapi/mrkeyword-io-domains-api-openapi.yml
- filename: mrkeyword-io-keywords-api-openapi.yml
  format: yaml
  label: MrKeyword Keywords API
  slug: mrkeyword-io-keywords-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mrkeyword-io/openapi/mrkeyword-io-keywords-api-openapi.yml
- filename: mrkeyword-io-serp-api-openapi.yml
  format: yaml
  label: MrKeyword SERP API
  slug: mrkeyword-io-serp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mrkeyword-io/openapi/mrkeyword-io-serp-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mrkeyword.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 23 14:12:30 2027 GMT
  host: mrkeyword.io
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
name: MrKeyword Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MrKeyword, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: MrKeyword
provider_slug: mrkeyword-io
slug: mrkeyword-io-domain-security
source_filename: mrkeyword-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mrkeyword.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 23 14:12:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: mrkeyword.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mrkeyword-io/security/mrkeyword-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- SEO
- Keyword Research
- Rank Tracking
- Site Audit
- Backlinks
- MCP
- AI Agents
---
