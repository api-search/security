---
api_specs:
- filename: arc-prize-foundation-commands-api-openapi.yml
  format: yaml
  label: Arc Prize Foundation Commands API
  slug: arc-prize-foundation-commands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arc-prize-foundation/openapi/arc-prize-foundation-commands-api-openapi.yml
- filename: arc-prize-foundation-games-api-openapi.yml
  format: yaml
  label: Arc Prize Foundation Games API
  slug: arc-prize-foundation-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arc-prize-foundation/openapi/arc-prize-foundation-games-api-openapi.yml
- filename: arc-prize-foundation-scorecards-api-openapi.yml
  format: yaml
  label: Arc Prize Foundation Scorecards API
  slug: arc-prize-foundation-scorecards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arc-prize-foundation/openapi/arc-prize-foundation-scorecards-api-openapi.yml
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
  domain: arcprize.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 10 23:59:59 2027 GMT
  host: arcprize.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 06:24:04 2027 GMT
  host: docs.arcprize.org
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 29 09:25:16 2027 GMT
  host: three.arcprize.org
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Arc Prize Foundation Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Arc Prize Foundation, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Arc Prize Foundation
provider_slug: arc-prize-foundation
slug: arc-prize-foundation-domain-security
source_filename: arc-prize-foundation-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: arcprize.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 23:59:59 2027 GMT\n  hsts: false\n- host: docs.arcprize.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 06:24:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: three.arcprize.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 29 09:25:16 2027 GMT\n  hsts: false\ndomains:\n- domain: arcprize.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/arc-prize-foundation/security/arc-prize-foundation-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- AGI
- Benchmarks
- Agents
- Reasoning
- Machine Learning
- Non-Profit
---
