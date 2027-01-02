---
api_specs:
- filename: traveler-md-discovery-api-openapi.yml
  format: yaml
  label: TravelAI Solutions Inc. Discovery API
  slug: traveler-md-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traveler-md/openapi/traveler-md-discovery-api-openapi.yml
- filename: traveler-md-mcp-api-openapi.yml
  format: yaml
  label: TravelAI Solutions Inc. MCP API
  slug: traveler-md-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traveler-md/openapi/traveler-md-mcp-api-openapi.yml
- filename: traveler-md-oauth-api-openapi.yml
  format: yaml
  label: TravelAI Solutions Inc. OAuth API
  slug: traveler-md-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traveler-md/openapi/traveler-md-oauth-api-openapi.yml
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
  domain: traveler.md
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 25 02:04:41 2027 GMT
  host: traveler.md
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 24 23:59:59 2027 GMT
  host: mcp.traveler.md
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: TravelAI Solutions Inc. Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TravelAI Solutions Inc., probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: TravelAI Solutions Inc.
provider_slug: traveler-md
slug: traveler-md-domain-security
source_filename: traveler-md-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: traveler.md\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 02:04:41 2027 GMT\n  hsts: false\n- host: mcp.traveler.md\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 24 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: traveler.md\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/traveler-md/security/traveler-md-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Travel
- Artificial Intelligence
- Memory
- Platform
---
