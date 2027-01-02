---
api_specs:
- filename: fintoc-openapi-generated.yml
  format: yaml
  label: Fintoc API
  slug: fintoc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintoc/openapi/_ae-authored/fintoc-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-12-16'
    index:
    - alpn:
      - h2
      target: mcp.fintoc.com
    published: true
  dnssec: true
  domain: fintoc.com
  spf: true
hosts:
- cert_expires: Feb 13 19:04:47 2027 GMT
  host: fintoc.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Fintoc Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fintoc, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Fintoc
provider_slug: fintoc
slug: fintoc-domain-security
source_filename: fintoc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fintoc.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 19:04:47 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: fintoc.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-16'\n    published: true\n    index:\n    - target: mcp.fintoc.com\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/fintoc/security/fintoc-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Payments
- Fintech
- Chile
- B2B
---
