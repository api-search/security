---
api_specs:
- filename: xmrtousdc-xyz-agent-api-openapi.yml
  format: yaml
  label: Swapper Agent API
  slug: xmrtousdc-xyz-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xmrtousdc-xyz/openapi/xmrtousdc-xyz-agent-api-openapi.yml
- filename: xmrtousdc-xyz-discovery-api-openapi.yml
  format: yaml
  label: Swapper Discovery API
  slug: xmrtousdc-xyz-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xmrtousdc-xyz/openapi/xmrtousdc-xyz-discovery-api-openapi.yml
- filename: xmrtousdc-xyz-swap-api-openapi.yml
  format: yaml
  label: Swapper Swap API
  slug: xmrtousdc-xyz-swap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xmrtousdc-xyz/openapi/xmrtousdc-xyz-swap-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: xmrtousdc.xyz
  spf: false
hosts:
- cert_expires: Jan  8 17:40:31 2027 GMT
  host: xmrtousdc.xyz
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Swapper Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Swapper, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: Swapper
provider_slug: xmrtousdc-xyz
slug: xmrtousdc-xyz-domain-security
source_filename: xmrtousdc-xyz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: xmrtousdc.xyz\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  8 17:40:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: xmrtousdc.xyz\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xmrtousdc-xyz/security/xmrtousdc-xyz-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Swap
- Cryptocurrency
- DeFi
- Agents
---
