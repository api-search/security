---
api_specs:
- filename: base-operations-analytics-api-openapi.yml
  format: yaml
  label: Base Operations Analytics API
  slug: base-operations-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/base-operations/openapi/base-operations-analytics-api-openapi.yml
- filename: base-operations-base-score-api-openapi.yml
  format: yaml
  label: Base Operations Base Score API
  slug: base-operations-base-score-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/base-operations/openapi/base-operations-base-score-api-openapi.yml
- filename: base-operations-change-detection-api-openapi.yml
  format: yaml
  label: Base Operations Change Detection API
  slug: base-operations-change-detection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/base-operations/openapi/base-operations-change-detection-api-openapi.yml
- filename: base-operations-key-takeaways-api-openapi.yml
  format: yaml
  label: Base Operations Key Takeaways API
  slug: base-operations-key-takeaways-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/base-operations/openapi/base-operations-key-takeaways-api-openapi.yml
- filename: base-operations-public-charts-api-openapi.yml
  format: yaml
  label: Base Operations Public Charts API
  slug: base-operations-public-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/base-operations/openapi/base-operations-public-charts-api-openapi.yml
- filename: base-operations-radius-charts-api-openapi.yml
  format: yaml
  label: Base Operations Radius Charts API
  slug: base-operations-radius-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/base-operations/openapi/base-operations-radius-charts-api-openapi.yml
- filename: base-operations-saved-location-charts-api-openapi.yml
  format: yaml
  label: Base Operations Saved Location Charts API
  slug: base-operations-saved-location-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/base-operations/openapi/base-operations-saved-location-charts-api-openapi.yml
- filename: base-operations-saved-location-radius-charts-api-openapi.yml
  format: yaml
  label: Base Operations Saved Location Radius Charts API
  slug: base-operations-saved-location-radius-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/base-operations/openapi/base-operations-saved-location-radius-charts-api-openapi.yml
- filename: base-operations-saved-locations-api-openapi.yml
  format: yaml
  label: Base Operations Saved Locations API
  slug: base-operations-saved-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/base-operations/openapi/base-operations-saved-locations-api-openapi.yml
- filename: base-operations-source-categories-api-openapi.yml
  format: yaml
  label: Base Operations Source Categories API
  slug: base-operations-source-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/base-operations/openapi/base-operations-source-categories-api-openapi.yml
- filename: base-operations-threat-categories-api-openapi.yml
  format: yaml
  label: Base Operations Threat Categories API
  slug: base-operations-threat-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/base-operations/openapi/base-operations-threat-categories-api-openapi.yml
- filename: base-operations-threats-api-openapi.yml
  format: yaml
  label: Base Operations Threats API
  slug: base-operations-threats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/base-operations/openapi/base-operations-threats-api-openapi.yml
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
  domain: baseoperations.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: baseoperationsenterprise.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  7 19:42:56 2027 GMT
  host: www.baseoperations.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Jun 26 08:26:00 2027 GMT
  host: api.baseoperationsenterprise.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Base Operations Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Base Operations, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Base Operations
provider_slug: base-operations
slug: base-operations-domain-security
source_filename: base-operations-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.baseoperations.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 19:42:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.baseoperationsenterprise.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 26 08:26:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: baseoperations.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: baseoperationsenterprise.com\n  dnssec: false\n  dnssec_validated:\
  \ false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/base-operations/security/base-operations-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Threat Intelligence
- Security
- Risk Management
- Physical Security
- Crime
- Geospatial
- Public Safety
- Risk Scoring
---
