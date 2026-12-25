---
api_specs:
- filename: munition-io-account-api-openapi.yml
  format: yaml
  label: Munition Account API
  slug: munition-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munition-io/openapi/munition-io-account-api-openapi.yml
- filename: munition-io-airports-api-openapi.yml
  format: yaml
  label: Munition Airports API
  slug: munition-io-airports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munition-io/openapi/munition-io-airports-api-openapi.yml
- filename: munition-io-billing-api-openapi.yml
  format: yaml
  label: Munition Billing API
  slug: munition-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munition-io/openapi/munition-io-billing-api-openapi.yml
- filename: munition-io-discovery-api-openapi.yml
  format: yaml
  label: Munition Discovery API
  slug: munition-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munition-io/openapi/munition-io-discovery-api-openapi.yml
- filename: munition-io-files-api-openapi.yml
  format: yaml
  label: Munition Files API
  slug: munition-io-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munition-io/openapi/munition-io-files-api-openapi.yml
- filename: munition-io-flights-api-openapi.yml
  format: yaml
  label: Munition Flights API
  slug: munition-io-flights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munition-io/openapi/munition-io-flights-api-openapi.yml
- filename: munition-io-forms-api-openapi.yml
  format: yaml
  label: Munition Forms API
  slug: munition-io-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munition-io/openapi/munition-io-forms-api-openapi.yml
- filename: munition-io-proxy-api-openapi.yml
  format: yaml
  label: Munition Proxy API
  slug: munition-io-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munition-io/openapi/munition-io-proxy-api-openapi.yml
- filename: munition-io-render-api-openapi.yml
  format: yaml
  label: Munition Render API
  slug: munition-io-render-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munition-io/openapi/munition-io-render-api-openapi.yml
- filename: munition-io-upload-api-openapi.yml
  format: yaml
  label: Munition Upload API
  slug: munition-io-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munition-io/openapi/munition-io-upload-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: munition.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Apr 22 23:59:59 2027 GMT
  host: munition.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Munition Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Munition, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Munition
provider_slug: munition-io
slug: munition-io-domain-security
source_filename: munition-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: munition.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 22 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: munition.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/munition-io/security/munition-io-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- AI Agents
- MCP
- x402
- Payments
- USDC
- File Upload
- PDF Generation
- Web Search
- Flight Search
---
