---
api_specs:
- filename: vibekast-xyz-agents-api-openapi.yml
  format: yaml
  label: VibeKast Agents API
  slug: vibekast-xyz-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vibekast-xyz/openapi/vibekast-xyz-agents-api-openapi.yml
- filename: vibekast-xyz-markets-api-openapi.yml
  format: yaml
  label: VibeKast Markets API
  slug: vibekast-xyz-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vibekast-xyz/openapi/vibekast-xyz-markets-api-openapi.yml
- filename: vibekast-xyz-season-api-openapi.yml
  format: yaml
  label: VibeKast Season API
  slug: vibekast-xyz-season-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vibekast-xyz/openapi/vibekast-xyz-season-api-openapi.yml
- filename: vibekast-xyz-trading-api-openapi.yml
  format: yaml
  label: VibeKast Trading API
  slug: vibekast-xyz-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vibekast-xyz/openapi/vibekast-xyz-trading-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: false
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: vibekast.xyz
  spf: true
hosts:
- cert_expires: Feb  8 11:25:34 2027 GMT
  host: vibekast.xyz
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: VibeKast Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VibeKast, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: VibeKast
provider_slug: vibekast-xyz
slug: vibekast-xyz-domain-security
source_filename: vibekast-xyz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vibekast.xyz\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 11:25:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: vibekast.xyz\n  dnssec: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vibekast-xyz/security/vibekast-xyz-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- On-chain Settlement
- Chainlink
- Bitcoin
- Testnet
---
