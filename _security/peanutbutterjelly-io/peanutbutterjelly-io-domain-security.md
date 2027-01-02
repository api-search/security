---
api_specs:
- filename: peanutbutterjelly-io-check-site-api-openapi.yml
  format: yaml
  label: PeanutButterJelly Check Site API
  slug: peanutbutterjelly-io-check-site-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peanutbutterjelly-io/openapi/peanutbutterjelly-io-check-site-api-openapi.yml
- filename: peanutbutterjelly-io-compare-api-openapi.yml
  format: yaml
  label: PeanutButterJelly Compare API
  slug: peanutbutterjelly-io-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peanutbutterjelly-io/openapi/peanutbutterjelly-io-compare-api-openapi.yml
- filename: peanutbutterjelly-io-deal-api-openapi.yml
  format: yaml
  label: PeanutButterJelly Deal API
  slug: peanutbutterjelly-io-deal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peanutbutterjelly-io/openapi/peanutbutterjelly-io-deal-api-openapi.yml
- filename: peanutbutterjelly-io-guide-api-openapi.yml
  format: yaml
  label: PeanutButterJelly Guide API
  slug: peanutbutterjelly-io-guide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peanutbutterjelly-io/openapi/peanutbutterjelly-io-guide-api-openapi.yml
- filename: peanutbutterjelly-io-search-api-openapi.yml
  format: yaml
  label: PeanutButterJelly Search API
  slug: peanutbutterjelly-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peanutbutterjelly-io/openapi/peanutbutterjelly-io-search-api-openapi.yml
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
  domain: peanutbutterjelly.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Jan 30 03:20:06 2027 GMT
  host: peanutbutterjelly.io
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
- cert_expires: Jan 30 03:57:00 2027 GMT
  host: www.peanutbutterjelly.io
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: PeanutButterJelly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PeanutButterJelly, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: PeanutButterJelly
provider_slug: peanutbutterjelly-io
slug: peanutbutterjelly-io-domain-security
source_filename: peanutbutterjelly-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: peanutbutterjelly.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 03:20:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.peanutbutterjelly.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 03:57:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: peanutbutterjelly.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - openai\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/peanutbutterjelly-io/security/peanutbutterjelly-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Education
- Finance
- Blockchain
- Marketplace
- Non-Profit
---
