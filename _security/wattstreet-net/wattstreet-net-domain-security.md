---
api_specs:
- filename: wattstreet-net-api-openapi.json
  format: json
  label: Watt Street API API
  slug: watt-street-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wattstreet-net/openapi/_original/wattstreet-net-api-openapi.json
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: wattstreet.net
  spf: true
hosts:
- cert_expires: Jan 13 00:09:52 2027 GMT
  host: wattstreet.net
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Watt Street Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Watt Street, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Watt Street
provider_slug: wattstreet-net
slug: wattstreet-net-domain-security
source_filename: wattstreet-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wattstreet.net\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 13 00:09:52 2027 GMT\n  hsts: false\ndomains:\n- domain: wattstreet.net\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wattstreet-net/security/wattstreet-net-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Energy
- Grid
- Data
- Transparency
---
