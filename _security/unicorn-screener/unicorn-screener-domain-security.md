---
api_specs:
- filename: unicorn-screener-agent-api-openapi.yml
  format: yaml
  label: Unicorn Screener Agent API
  slug: unicorn-screener-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unicorn-screener/openapi/unicorn-screener-agent-api-openapi.yml
- filename: unicorn-screener-autocomplete-api-openapi.yml
  format: yaml
  label: Unicorn Screener Autocomplete API
  slug: unicorn-screener-autocomplete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unicorn-screener/openapi/unicorn-screener-autocomplete-api-openapi.yml
- filename: unicorn-screener-request-report-api-openapi.yml
  format: yaml
  label: Unicorn Screener Request Report API
  slug: unicorn-screener-request-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unicorn-screener/openapi/unicorn-screener-request-report-api-openapi.yml
- filename: unicorn-screener-screen-status-api-openapi.yml
  format: yaml
  label: Unicorn Screener Screen Status API
  slug: unicorn-screener-screen-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unicorn-screener/openapi/unicorn-screener-screen-status-api-openapi.yml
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
  domain: unicornscreener.vc
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 17 22:02:04 2027 GMT
  host: unicornscreener.vc
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Unicorn Screener Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Unicorn Screener, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Unicorn Screener
provider_slug: unicorn-screener
slug: unicorn-screener-domain-security
source_filename: unicorn-screener-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: unicornscreener.vc\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 22:02:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: unicornscreener.vc\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/unicorn-screener/security/unicorn-screener-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Venture Capital
- Startups
- Company Research
- Screening
- Investing
- AI Agents
---
