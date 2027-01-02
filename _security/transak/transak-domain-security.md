---
api_specs:
- filename: transak-core-openapi-generated.yml
  format: yaml
  label: Transak core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transak/openapi/_ae-authored/transak-core-openapi-generated.yml
- filename: transak-public-openapi-generated.yml
  format: yaml
  label: Transak public API
  slug: public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transak/openapi/_ae-authored/transak-public-openapi-generated.yml
- filename: transak-whitelabel-openapi-generated.yml
  format: yaml
  label: Transak whitelabel API
  slug: whitelabel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/transak/openapi/_ae-authored/transak-whitelabel-openapi-generated.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: transak.com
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
  - google
  - microsoft
  - notion
  - openai
  - slack
hosts:
- cert_expires: Jan 29 16:08:02 2027 GMT
  host: transak.com
  hsts: true
  hsts_max_age: 15552000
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
name: Transak Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Transak, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Transak
provider_slug: transak
slug: transak-domain-security
source_filename: transak-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: transak.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 16:08:02 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: transak.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - notion\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/transak/security/transak-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Crypto On-Ramp
- Crypto Off‑ramp
- KYC
- Virtual Accounts
- Web3 Infrastructure
---
