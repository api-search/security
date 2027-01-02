---
api_specs:
- filename: climbcast-io-admin-api-openapi.yml
  format: yaml
  label: ClimbCast Admin API
  slug: climbcast-io-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climbcast-io/openapi/climbcast-io-admin-api-openapi.yml
- filename: climbcast-io-agent-api-openapi.yml
  format: yaml
  label: ClimbCast Agent API
  slug: climbcast-io-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climbcast-io/openapi/climbcast-io-agent-api-openapi.yml
- filename: climbcast-io-areas-api-openapi.yml
  format: yaml
  label: ClimbCast Areas API
  slug: climbcast-io-areas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climbcast-io/openapi/climbcast-io-areas-api-openapi.yml
- filename: climbcast-io-conditions-api-openapi.yml
  format: yaml
  label: ClimbCast Conditions API
  slug: climbcast-io-conditions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climbcast-io/openapi/climbcast-io-conditions-api-openapi.yml
- filename: climbcast-io-flags-api-openapi.yml
  format: yaml
  label: ClimbCast Flags API
  slug: climbcast-io-flags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climbcast-io/openapi/climbcast-io-flags-api-openapi.yml
- filename: climbcast-io-health-api-openapi.yml
  format: yaml
  label: ClimbCast Health API
  slug: climbcast-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climbcast-io/openapi/climbcast-io-health-api-openapi.yml
- filename: climbcast-io-me-api-openapi.yml
  format: yaml
  label: ClimbCast Me API
  slug: climbcast-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climbcast-io/openapi/climbcast-io-me-api-openapi.yml
- filename: climbcast-io-mountains-api-openapi.yml
  format: yaml
  label: ClimbCast Mountains API
  slug: climbcast-io-mountains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climbcast-io/openapi/climbcast-io-mountains-api-openapi.yml
- filename: climbcast-io-parties-api-openapi.yml
  format: yaml
  label: ClimbCast Parties API
  slug: climbcast-io-parties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climbcast-io/openapi/climbcast-io-parties-api-openapi.yml
- filename: climbcast-io-snotel-api-openapi.yml
  format: yaml
  label: ClimbCast Snotel API
  slug: climbcast-io-snotel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climbcast-io/openapi/climbcast-io-snotel-api-openapi.yml
- filename: climbcast-io-sync-api-openapi.yml
  format: yaml
  label: ClimbCast Sync API
  slug: climbcast-io-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climbcast-io/openapi/climbcast-io-sync-api-openapi.yml
- filename: climbcast-io-weather-api-openapi.yml
  format: yaml
  label: ClimbCast Weather API
  slug: climbcast-io-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/climbcast-io/openapi/climbcast-io-weather-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: climbcast.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  4 23:12:57 2027 GMT
  host: climbcast.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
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
name: ClimbCast Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ClimbCast, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ClimbCast
provider_slug: climbcast-io
slug: climbcast-io-domain-security
source_filename: climbcast-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: climbcast.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 23:12:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: climbcast.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/climbcast-io/security/climbcast-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Weather
- Outdoor Recreation
- Mountaineering
- Avalanche
- Forecasting
- MCP
- Trip Planning
---
