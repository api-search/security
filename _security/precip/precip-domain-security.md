---
api_specs:
- filename: precip-account-organizations-api-openapi.yml
  format: yaml
  label: Precip Account & Organizations API
  slug: precip-account-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precip/openapi/precip-account-organizations-api-openapi.yml
- filename: precip-alert-rules-api-openapi.yml
  format: yaml
  label: Precip Alert Rules API
  slug: precip-alert-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precip/openapi/precip-alert-rules-api-openapi.yml
- filename: precip-atmospheric-data-api-openapi.yml
  format: yaml
  label: Precip Atmospheric Data API
  slug: precip-atmospheric-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precip/openapi/precip-atmospheric-data-api-openapi.yml
- filename: precip-bulk-export-api-openapi.yml
  format: yaml
  label: Precip Bulk Export API
  slug: precip-bulk-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precip/openapi/precip-bulk-export-api-openapi.yml
- filename: precip-embed-widgets-api-openapi.yml
  format: yaml
  label: Precip Embed Widgets API
  slug: precip-embed-widgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precip/openapi/precip-embed-widgets-api-openapi.yml
- filename: precip-forecast-api-openapi.yml
  format: yaml
  label: Precip Forecast API
  slug: precip-forecast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precip/openapi/precip-forecast-api-openapi.yml
- filename: precip-map-services-api-openapi.yml
  format: yaml
  label: Precip Map Services API
  slug: precip-map-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precip/openapi/precip-map-services-api-openapi.yml
- filename: precip-mcp-servers-api-openapi.yml
  format: yaml
  label: Precip MCP Servers API
  slug: precip-mcp-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precip/openapi/precip-mcp-servers-api-openapi.yml
- filename: precip-pay-per-use-x402-api-openapi.yml
  format: yaml
  label: Precip Pay-per-use (x402) API
  slug: precip-pay-per-use-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precip/openapi/precip-pay-per-use-x402-api-openapi.yml
- filename: precip-precipitation-data-api-openapi.yml
  format: yaml
  label: Precip Precipitation Data API
  slug: precip-precipitation-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precip/openapi/precip-precipitation-data-api-openapi.yml
- filename: precip-saved-locations-api-openapi.yml
  format: yaml
  label: Precip Saved Locations API
  slug: precip-saved-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precip/openapi/precip-saved-locations-api-openapi.yml
- filename: precip-soil-data-api-openapi.yml
  format: yaml
  label: Precip Soil Data API
  slug: precip-soil-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precip/openapi/precip-soil-data-api-openapi.yml
- filename: precip-webhooks-api-openapi.yml
  format: yaml
  label: Precip Webhooks API
  slug: precip-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precip/openapi/precip-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: precip.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Feb 11 12:46:22 2027 GMT
  host: precip.ai
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Precip Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Precip, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Precip
provider_slug: precip
slug: precip-domain-security
source_filename: precip-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: precip.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 12:46:22 2027 GMT\n  hsts: false\ndomains:\n- domain: precip.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/precip/security/precip-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Weather
- Precipitation
- Climate
- Agriculture
- Geospatial
- Soil Moisture
- MCP
- x402
- Webhook
---
