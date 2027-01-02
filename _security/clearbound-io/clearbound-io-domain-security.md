---
api_specs:
- filename: clearbound-io-check-api-openapi.yml
  format: yaml
  label: Clearbound Check API
  slug: clearbound-io-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearbound-io/openapi/clearbound-io-check-api-openapi.yml
- filename: clearbound-io-mcp-api-openapi.yml
  format: yaml
  label: Clearbound MCP API
  slug: clearbound-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearbound-io/openapi/clearbound-io-mcp-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: clearbound.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 22 01:59:32 2027 GMT
  host: clearbound.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Clearbound Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Clearbound, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Clearbound
provider_slug: clearbound-io
slug: clearbound-io-domain-security
source_filename: clearbound-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: clearbound.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 22 01:59:32 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: clearbound.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/clearbound-io/security/clearbound-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Wildfire
- Compliance
- Real Estate
- Insurance
- Geospatial
- California
- Property Data
- MCP
---
