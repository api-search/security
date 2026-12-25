---
api_specs:
- filename: forlab-io-analyze-api-openapi.yml
  format: yaml
  label: ForLab Geo API Analyze API
  slug: forlab-io-analyze-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forlab-io/openapi/forlab-io-analyze-api-openapi.yml
- filename: forlab-io-capabilities-api-openapi.yml
  format: yaml
  label: ForLab Geo API Capabilities API
  slug: forlab-io-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forlab-io/openapi/forlab-io-capabilities-api-openapi.yml
- filename: forlab-io-contains-api-openapi.yml
  format: yaml
  label: ForLab Geo API Contains API
  slug: forlab-io-contains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forlab-io/openapi/forlab-io-contains-api-openapi.yml
- filename: forlab-io-countries-api-openapi.yml
  format: yaml
  label: ForLab Geo API Countries API
  slug: forlab-io-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forlab-io/openapi/forlab-io-countries-api-openapi.yml
- filename: forlab-io-format-api-openapi.yml
  format: yaml
  label: ForLab Geo API Format API
  slug: forlab-io-format-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forlab-io/openapi/forlab-io-format-api-openapi.yml
- filename: forlab-io-ip-api-openapi.yml
  format: yaml
  label: ForLab Geo API Ip API
  slug: forlab-io-ip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forlab-io/openapi/forlab-io-ip-api-openapi.yml
- filename: forlab-io-meta-api-openapi.yml
  format: yaml
  label: ForLab Geo API Meta API
  slug: forlab-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forlab-io/openapi/forlab-io-meta-api-openapi.yml
- filename: forlab-io-nearby-api-openapi.yml
  format: yaml
  label: ForLab Geo API Nearby API
  slug: forlab-io-nearby-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forlab-io/openapi/forlab-io-nearby-api-openapi.yml
- filename: forlab-io-phone-api-openapi.yml
  format: yaml
  label: ForLab Geo API Phone API
  slug: forlab-io-phone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forlab-io/openapi/forlab-io-phone-api-openapi.yml
- filename: forlab-io-places-api-openapi.yml
  format: yaml
  label: ForLab Geo API Places API
  slug: forlab-io-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forlab-io/openapi/forlab-io-places-api-openapi.yml
- filename: forlab-io-postal-api-openapi.yml
  format: yaml
  label: ForLab Geo API Postal API
  slug: forlab-io-postal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forlab-io/openapi/forlab-io-postal-api-openapi.yml
- filename: forlab-io-timezone-api-openapi.yml
  format: yaml
  label: ForLab Geo API Timezone API
  slug: forlab-io-timezone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forlab-io/openapi/forlab-io-timezone-api-openapi.yml
- filename: forlab-io-health-api-openapi.yml
  format: yaml
  label: ForLab Geo API Health API
  slug: forlab-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forlab-io/openapi/forlab-io-health-api-openapi.yml
- filename: forlab-io-openapi-json-api-openapi.yml
  format: yaml
  label: ForLab Geo API Openapi.json API
  slug: forlab-io-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forlab-io/openapi/forlab-io-openapi-json-api-openapi.yml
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
  domain: forlab.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 25 17:20:25 2027 GMT
  host: api.forlab.io
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ForLab Geo API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ForLab Geo API, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ForLab Geo API
provider_slug: forlab-io
slug: forlab-io-domain-security
source_filename: forlab-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: api.forlab.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 17:20:25 2027 GMT\n  hsts: null\ndomains:\n- domain: forlab.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/forlab-io/security/forlab-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Geocoding
- Geospatial
- Boundaries
- Time Zones
- Postal Codes
- Reference Data
- MCP
---
