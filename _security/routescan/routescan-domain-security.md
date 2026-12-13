---
api_specs:
- filename: routescan-avm-api-openapi.yml
  format: yaml
  label: Routescan AVM API
  slug: routescan-avm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/routescan/openapi/routescan-avm-api-openapi.yml
- filename: routescan-etherscan-api-openapi.yml
  format: yaml
  label: Routescan Etherscan API
  slug: routescan-etherscan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/routescan/openapi/routescan-etherscan-api-openapi.yml
- filename: routescan-evm-api-openapi.yml
  format: yaml
  label: Routescan EVM API
  slug: routescan-evm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/routescan/openapi/routescan-evm-api-openapi.yml
- filename: routescan-misc-api-openapi.yml
  format: yaml
  label: Routescan Misc API
  slug: routescan-misc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/routescan/openapi/routescan-misc-api-openapi.yml
- filename: routescan-pvm-api-openapi.yml
  format: yaml
  label: Routescan PVM API
  slug: routescan-pvm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/routescan/openapi/routescan-pvm-api-openapi.yml
- filename: routescan-staking-api-openapi.yml
  format: yaml
  label: Routescan Staking API
  slug: routescan-staking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/routescan/openapi/routescan-staking-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dnssec: false
  domain: routescan.io
  spf: true
hosts:
- cert_expires: Apr 12 23:59:59 2027 GMT
  host: routescan.io
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Routescan Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Routescan, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Routescan
provider_slug: routescan
slug: routescan-domain-security
source_filename: routescan-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-10-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: routescan.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 12 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: routescan.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n"
source_yaml_url: https://artifacts.apis.io/routescan/security/routescan-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
