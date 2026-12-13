---
api_specs:
- filename: code4rena-openapi-generated.yml
  format: yaml
  label: Code4rena API
  slug: code4rena-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/code4rena/openapi/_ae-authored/code4rena-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: code4rena.com
  spf: true
hosts:
- cert_expires: Jun  9 13:17:19 2027 GMT
  host: code4rena.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Code4rena Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Code4rena, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Code4rena
provider_slug: code4rena
slug: code4rena-domain-security
source_filename: code4rena-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: code4rena.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  9 13:17:19 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: code4rena.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/code4rena/security/code4rena-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Security
- Smart Contracts
- Web3
- DeFi
- Auditing
- Bug Bounty
- Blockchain
---
