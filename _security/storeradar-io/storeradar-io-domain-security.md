---
api_specs:
- filename: storeradar-io-discovery-api-openapi.yml
  format: yaml
  label: StoreRadar Discovery API
  slug: storeradar-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storeradar-io/openapi/storeradar-io-discovery-api-openapi.yml
- filename: storeradar-io-enrichment-api-openapi.yml
  format: yaml
  label: StoreRadar Enrichment API
  slug: storeradar-io-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storeradar-io/openapi/storeradar-io-enrichment-api-openapi.yml
- filename: storeradar-io-exports-api-openapi.yml
  format: yaml
  label: StoreRadar Exports API
  slug: storeradar-io-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storeradar-io/openapi/storeradar-io-exports-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-11-26'
    index:
    - alpn:
      - h3
      - h2
      target: www.storeradar.io
    published: true
  dnssec: true
  domain: storeradar.io
  spf: true
hosts:
- cert_expires: Feb 14 07:31:26 2027 GMT
  host: storeradar.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: StoreRadar Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for StoreRadar, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: StoreRadar
provider_slug: storeradar-io
slug: storeradar-io-domain-security
source_filename: storeradar-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: storeradar.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 07:31:26 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: storeradar.io\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-26'\n    published: true\n    index:\n    - target: www.storeradar.io\n      alpn:\n      - h3\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/storeradar-io/security/storeradar-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Shopify
- Leads
- Data
- CSV
---
