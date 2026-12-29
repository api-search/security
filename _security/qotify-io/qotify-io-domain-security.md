---
api_specs:
- filename: qotify-io-markets-api-openapi.yml
  format: yaml
  label: Qotify Markets API
  slug: qotify-io-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qotify-io/openapi/qotify-io-markets-api-openapi.yml
- filename: qotify-io-offers-api-openapi.yml
  format: yaml
  label: Qotify Offers API
  slug: qotify-io-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qotify-io/openapi/qotify-io-offers-api-openapi.yml
- filename: qotify-io-strategy-templates-api-openapi.yml
  format: yaml
  label: Qotify Strategy Templates API
  slug: qotify-io-strategy-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qotify-io/openapi/qotify-io-strategy-templates-api-openapi.yml
- filename: qotify-io-trial-link-api-openapi.yml
  format: yaml
  label: Qotify Trial Link API
  slug: qotify-io-trial-link-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qotify-io/openapi/qotify-io-trial-link-api-openapi.yml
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
  domain: qotify.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 14:41:35 2027 GMT
  host: qotify.io
  hsts: false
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
name: Qotify Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Qotify, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Qotify
provider_slug: qotify-io
slug: qotify-io-domain-security
source_filename: qotify-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: qotify.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 14:41:35 2027 GMT\n  hsts: false\ndomains:\n- domain: qotify.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/qotify-io/security/qotify-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Trading
- Trading Bots
- Algorithmic Trading
- Cryptocurrency
- AI Agents
- MCP
- Financial Services
---
