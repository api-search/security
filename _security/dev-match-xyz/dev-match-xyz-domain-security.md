---
api_specs:
- filename: dev-match-xyz-hiring-api-openapi.yml
  format: yaml
  label: Shapers Hiring API
  slug: dev-match-xyz-hiring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dev-match-xyz/openapi/dev-match-xyz-hiring-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: shapers.si
  spf: false
hosts:
- cert_expires: Feb  9 18:37:53 2027 GMT
  host: shapers.si
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  9 18:37:53 2027 GMT
  host: mcp.shapers.si
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Shapers Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Shapers, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Shapers
provider_slug: dev-match-xyz
slug: dev-match-xyz-domain-security
source_filename: dev-match-xyz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: shapers.si\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 18:37:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mcp.shapers.si\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 18:37:53 2027 GMT\n  hsts: false\ndomains:\n- domain: shapers.si\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dev-match-xyz/security/dev-match-xyz-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Engineering
- Hiring
- Deep Tech
- Artificial Intelligence
- Platform
---
