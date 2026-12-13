---
api_specs:
- filename: stackerscan-com-openapi-generated.yml
  format: yaml
  label: Stackerscan API
  slug: stackerscan-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackerscan-com/openapi/_ae-authored/stackerscan-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: stackerscan.com
  spf: true
hosts:
- cert_expires: Feb  5 11:54:15 2027 GMT
  host: stackerscan.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Stackerscan Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Stackerscan, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Stackerscan
provider_slug: stackerscan-com
slug: stackerscan-com-domain-security
source_filename: stackerscan-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stackerscan.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 11:54:15 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: stackerscan.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stackerscan-com/security/stackerscan-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Precious Metals
- Portfolio Tracker
- Artificial Intelligence
- Finance
---
