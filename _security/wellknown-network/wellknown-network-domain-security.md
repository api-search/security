---
api_specs:
- filename: wellknown-network-discovery-api-openapi.yml
  format: yaml
  label: Wellknown Discovery API
  slug: wellknown-network-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wellknown-network/openapi/wellknown-network-discovery-api-openapi.yml
- filename: wellknown-network-records-api-openapi.yml
  format: yaml
  label: Wellknown Records API
  slug: wellknown-network-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wellknown-network/openapi/wellknown-network-records-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: wellknown.network
  spf: true
hosts:
- cert_expires: Feb  5 04:47:36 2027 GMT
  host: wellknown.network
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Wellknown Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wellknown, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Wellknown
provider_slug: wellknown-network
slug: wellknown-network-domain-security
source_filename: wellknown-network-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wellknown.network\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 04:47:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: wellknown.network\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wellknown-network/security/wellknown-network-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Index
- Agents
- MCP
- Platform
---
