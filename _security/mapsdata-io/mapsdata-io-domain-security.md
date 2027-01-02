---
api_specs:
- filename: mapsdata-io-authentication-api-openapi.yml
  format: yaml
  label: Mapsdata Authentication API
  slug: mapsdata-io-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsdata-io/openapi/mapsdata-io-authentication-api-openapi.yml
- filename: mapsdata-io-billing-api-openapi.yml
  format: yaml
  label: Mapsdata Billing API
  slug: mapsdata-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsdata-io/openapi/mapsdata-io-billing-api-openapi.yml
- filename: mapsdata-io-businesses-api-openapi.yml
  format: yaml
  label: Mapsdata Businesses API
  slug: mapsdata-io-businesses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsdata-io/openapi/mapsdata-io-businesses-api-openapi.yml
- filename: mapsdata-io-categories-api-openapi.yml
  format: yaml
  label: Mapsdata Categories API
  slug: mapsdata-io-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsdata-io/openapi/mapsdata-io-categories-api-openapi.yml
- filename: mapsdata-io-config-api-openapi.yml
  format: yaml
  label: Mapsdata Config API
  slug: mapsdata-io-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsdata-io/openapi/mapsdata-io-config-api-openapi.yml
- filename: mapsdata-io-developer-api-openapi.yml
  format: yaml
  label: Mapsdata Developer API
  slug: mapsdata-io-developer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsdata-io/openapi/mapsdata-io-developer-api-openapi.yml
- filename: mapsdata-io-feedback-api-openapi.yml
  format: yaml
  label: Mapsdata Feedback API
  slug: mapsdata-io-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsdata-io/openapi/mapsdata-io-feedback-api-openapi.yml
- filename: mapsdata-io-health-api-openapi.yml
  format: yaml
  label: Mapsdata Health API
  slug: mapsdata-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsdata-io/openapi/mapsdata-io-health-api-openapi.yml
- filename: mapsdata-io-lead-lists-api-openapi.yml
  format: yaml
  label: Mapsdata Lead Lists API
  slug: mapsdata-io-lead-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsdata-io/openapi/mapsdata-io-lead-lists-api-openapi.yml
- filename: mapsdata-io-locations-api-openapi.yml
  format: yaml
  label: Mapsdata Locations API
  slug: mapsdata-io-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsdata-io/openapi/mapsdata-io-locations-api-openapi.yml
- filename: mapsdata-io-mcp-oauth-api-openapi.yml
  format: yaml
  label: Mapsdata MCP OAUTH API
  slug: mapsdata-io-mcp-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsdata-io/openapi/mapsdata-io-mcp-oauth-api-openapi.yml
- filename: mapsdata-io-public-api-api-openapi.yml
  format: yaml
  label: Mapsdata Public API
  slug: mapsdata-io-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsdata-io/openapi/mapsdata-io-public-api-api-openapi.yml
- filename: mapsdata-io-webhooks-api-openapi.yml
  format: yaml
  label: Mapsdata Webhooks API
  slug: mapsdata-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsdata-io/openapi/mapsdata-io-webhooks-api-openapi.yml
- filename: mapsdata-io-workspace-api-openapi.yml
  format: yaml
  label: Mapsdata Workspace API
  slug: mapsdata-io-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mapsdata-io/openapi/mapsdata-io-workspace-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mapsdata.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 09:44:13 2027 GMT
  host: mapsdata.io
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
name: Mapsdata Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mapsdata, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Mapsdata
provider_slug: mapsdata-io
slug: mapsdata-io-domain-security
source_filename: mapsdata-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mapsdata.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 09:44:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: mapsdata.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mapsdata-io/security/mapsdata-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Google Maps
- Lead Generation
- Data Enrichment
- Local Business Data
- Sales Prospecting
- MCP
---
