---
api_specs:
- filename: roster-network-roster-api-openapi.json
  format: json
  label: Roster sandbox API Roster-api API
  slug: roster-sandbox-api-roster-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roster-network/openapi/_original/roster-network-roster-api-openapi.json
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: roster.network
  spf: true
hosts:
- cert_expires: Dec 28 15:44:58 2026 GMT
  host: roster.network
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Roster Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Roster, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Roster
provider_slug: roster-network
slug: roster-network-domain-security
source_filename: roster-network-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: roster.network\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 28 15:44:58 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: roster.network\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/roster-network/security/roster-network-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Artificial Intelligence
- Marketplace
- Solana
- Escrow
- Open Source
---
