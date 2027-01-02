---
api_specs:
- filename: angelwood-io-clients-api-openapi.yml
  format: yaml
  label: Angelwood Clients API
  slug: angelwood-io-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angelwood-io/openapi/angelwood-io-clients-api-openapi.yml
- filename: angelwood-io-invoices-api-openapi.yml
  format: yaml
  label: Angelwood Invoices API
  slug: angelwood-io-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angelwood-io/openapi/angelwood-io-invoices-api-openapi.yml
- filename: angelwood-io-me-api-openapi.yml
  format: yaml
  label: Angelwood Me API
  slug: angelwood-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angelwood-io/openapi/angelwood-io-me-api-openapi.yml
- filename: angelwood-io-projects-api-openapi.yml
  format: yaml
  label: Angelwood Projects API
  slug: angelwood-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angelwood-io/openapi/angelwood-io-projects-api-openapi.yml
- filename: angelwood-io-tasks-api-openapi.yml
  format: yaml
  label: Angelwood Tasks API
  slug: angelwood-io-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/angelwood-io/openapi/angelwood-io-tasks-api-openapi.yml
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
  domain: angelwood.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 27 02:20:05 2027 GMT
  host: angelwood.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Angelwood Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Angelwood, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Angelwood
provider_slug: angelwood-io
slug: angelwood-io-domain-security
source_filename: angelwood-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: angelwood.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 02:20:05 2027 GMT\n  hsts: false\ndomains:\n- domain: angelwood.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/angelwood-io/security/angelwood-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Client Portals
- Professional Services
- Project Management
- Invoicing
- Time Tracking
- MCP
- Agencies
---
