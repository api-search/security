---
api_specs:
- filename: reachsocial-dev-openapi.yml
  format: yaml
  label: ReachSocial API
  slug: reachsocial-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reachsocial-dev/openapi/reachsocial-dev-openapi.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: reachsocial.dev
  spf: true
hosts:
- cert_expires: Mar  6 20:41:01 2027 GMT
  host: reachsocial.dev
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ReachSocial Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ReachSocial, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: ReachSocial
provider_slug: reachsocial-dev
slug: reachsocial-dev-domain-security
source_filename: reachsocial-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: reachsocial.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 20:41:01 2027 GMT\n  hsts: null\ndomains:\n- domain: reachsocial.dev\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/reachsocial-dev/security/reachsocial-dev-domain-security.yml
summary_line: TLSv1.3
tags:
- Social
- Data
- Public
- Payments
- MCP
- Agents
- x402
---
