---
api_specs:
- filename: alphaloops-carriers-api-openapi.yml
  format: yaml
  label: AlphaLoops FMCSA Carrier Data API Carriers API
  slug: alphaloops-carriers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphaloops/openapi/alphaloops-carriers-api-openapi.yml
- filename: alphaloops-contacts-api-openapi.yml
  format: yaml
  label: AlphaLoops FMCSA Carrier Data API Contacts API
  slug: alphaloops-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphaloops/openapi/alphaloops-contacts-api-openapi.yml
- filename: alphaloops-inspections-api-openapi.yml
  format: yaml
  label: AlphaLoops FMCSA Carrier Data API Inspections API
  slug: alphaloops-inspections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphaloops/openapi/alphaloops-inspections-api-openapi.yml
- filename: alphaloops-vins-api-openapi.yml
  format: yaml
  label: AlphaLoops FMCSA Carrier Data API Vins API
  slug: alphaloops-vins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphaloops/openapi/alphaloops-vins-api-openapi.yml
- filename: alphaloops-custom-data-api-openapi.yml
  format: yaml
  label: AlphaLoops FMCSA Carrier Data API Custom Data API
  slug: alphaloops-custom-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphaloops/openapi/alphaloops-custom-data-api-openapi.yml
- filename: alphaloops-mc-sale-listings-api-openapi.yml
  format: yaml
  label: AlphaLoops FMCSA Carrier Data API Mc Sale Listings API
  slug: alphaloops-mc-sale-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphaloops/openapi/alphaloops-mc-sale-listings-api-openapi.yml
- filename: alphaloops-mc-sales-api-openapi.yml
  format: yaml
  label: AlphaLoops FMCSA Carrier Data API Mc Sales API
  slug: alphaloops-mc-sales-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphaloops/openapi/alphaloops-mc-sales-api-openapi.yml
- filename: alphaloops-peer-groups-api-openapi.yml
  format: yaml
  label: AlphaLoops FMCSA Carrier Data API Peer Groups API
  slug: alphaloops-peer-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphaloops/openapi/alphaloops-peer-groups-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: runalphaloops.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
hosts:
- cert_expires: Feb 26 19:39:14 2027 GMT
  host: www.runalphaloops.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 00:01:48 2027 GMT
  host: runalphaloops.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 14:15:37 2027 GMT
  host: mcp-freight.runalphaloops.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: AlphaLoops FMCSA Carrier Data API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AlphaLoops FMCSA Carrier Data API, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: AlphaLoops FMCSA Carrier Data API
provider_slug: alphaloops
slug: alphaloops-domain-security
source_filename: alphaloops-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.runalphaloops.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 19:39:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: runalphaloops.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 00:01:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: mcp-freight.runalphaloops.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 14:15:37 2027 GMT\n  hsts: null\ndomains:\n- domain: runalphaloops.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  - hubspot\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/alphaloops/security/alphaloops-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- fmcsa api
- safer web api
- dot lookup
- carrier data
- Freight
- Trucking
- Motor Carrier
- fleet intelligence
- Sales Intelligence
- MCP Server
- Contact Enrichment
- Risk Management
- Fraud Prevention
---
