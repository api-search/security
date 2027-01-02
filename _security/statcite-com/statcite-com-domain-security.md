---
api_specs:
- filename: statcite-com-compare-api-openapi.yml
  format: yaml
  label: StatCite Compare API
  slug: statcite-com-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statcite-com/openapi/statcite-com-compare-api-openapi.yml
- filename: statcite-com-fx-api-openapi.yml
  format: yaml
  label: StatCite Fx API
  slug: statcite-com-fx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statcite-com/openapi/statcite-com-fx-api-openapi.yml
- filename: statcite-com-health-api-openapi.yml
  format: yaml
  label: StatCite Health API
  slug: statcite-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statcite-com/openapi/statcite-com-health-api-openapi.yml
- filename: statcite-com-indicator-api-openapi.yml
  format: yaml
  label: StatCite Indicator API
  slug: statcite-com-indicator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statcite-com/openapi/statcite-com-indicator-api-openapi.yml
- filename: statcite-com-indicators-api-openapi.yml
  format: yaml
  label: StatCite Indicators API
  slug: statcite-com-indicators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statcite-com/openapi/statcite-com-indicators-api-openapi.yml
- filename: statcite-com-inflation-api-openapi.yml
  format: yaml
  label: StatCite Inflation API
  slug: statcite-com-inflation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statcite-com/openapi/statcite-com-inflation-api-openapi.yml
- filename: statcite-com-search-api-openapi.yml
  format: yaml
  label: StatCite Search API
  slug: statcite-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statcite-com/openapi/statcite-com-search-api-openapi.yml
- filename: statcite-com-series-api-openapi.yml
  format: yaml
  label: StatCite Series API
  slug: statcite-com-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statcite-com/openapi/statcite-com-series-api-openapi.yml
- filename: statcite-com-snapshot-api-openapi.yml
  format: yaml
  label: StatCite Snapshot API
  slug: statcite-com-snapshot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statcite-com/openapi/statcite-com-snapshot-api-openapi.yml
- filename: statcite-com-sources-api-openapi.yml
  format: yaml
  label: StatCite Sources API
  slug: statcite-com-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statcite-com/openapi/statcite-com-sources-api-openapi.yml
- filename: statcite-com-statcite-api-api-openapi.yml
  format: yaml
  label: StatCite StatCite API
  slug: statcite-com-statcite-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statcite-com/openapi/statcite-com-statcite-api-api-openapi.yml
- filename: statcite-com-status-api-openapi.yml
  format: yaml
  label: StatCite Status API
  slug: statcite-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statcite-com/openapi/statcite-com-status-api-openapi.yml
- filename: statcite-com-verify-api-openapi.yml
  format: yaml
  label: StatCite Verify API
  slug: statcite-com-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statcite-com/openapi/statcite-com-verify-api-openapi.yml
- filename: statcite-com-verify-claims-api-openapi.yml
  format: yaml
  label: StatCite Verify Claims API
  slug: statcite-com-verify-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statcite-com/openapi/statcite-com-verify-claims-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: statcite.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 18 04:39:45 2027 GMT
  host: statcite.com
  hsts: true
  hsts_max_age: 31536000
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
name: StatCite Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for StatCite, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: StatCite
provider_slug: statcite-com
slug: statcite-com-domain-security
source_filename: statcite-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: statcite.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 04:39:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: statcite.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/statcite-com/security/statcite-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Statistics
- Economics
- Free
- Open Data
---
