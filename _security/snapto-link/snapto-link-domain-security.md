---
api_specs:
- filename: snapto-link-openapi-generated.yml
  format: yaml
  label: Snapto API
  slug: snapto-link-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapto-link/openapi/_ae-authored/snapto-link-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: snapto.link
  spf: true
hosts:
- cert_expires: Jan 13 07:11:24 2027 GMT
  host: snapto.link
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Snapto Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Snapto, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Snapto
provider_slug: snapto-link
slug: snapto-link-domain-security
source_filename: snapto-link-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: snapto.link\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 13 07:11:24 2027 GMT\n  hsts: false\ndomains:\n- domain: snapto.link\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/snapto-link/security/snapto-link-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Link-in-bio
- AI Agents
- Analytics
- REST API
- MCP
---
