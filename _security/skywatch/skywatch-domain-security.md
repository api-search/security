---
api_specs:
- filename: skywatch-archive-search-api-openapi.yml
  format: yaml
  label: SkyWatch Archive Search API
  slug: skywatch-archive-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skywatch/openapi/skywatch-archive-search-api-openapi.yml
- filename: skywatch-cost-estimation-api-openapi.yml
  format: yaml
  label: SkyWatch Cost Estimation API
  slug: skywatch-cost-estimation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skywatch/openapi/skywatch-cost-estimation-api-openapi.yml
- filename: skywatch-interval-results-api-openapi.yml
  format: yaml
  label: SkyWatch Interval Results API
  slug: skywatch-interval-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skywatch/openapi/skywatch-interval-results-api-openapi.yml
- filename: skywatch-locations-api-openapi.yml
  format: yaml
  label: SkyWatch Locations API
  slug: skywatch-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skywatch/openapi/skywatch-locations-api-openapi.yml
- filename: skywatch-outputs-api-openapi.yml
  format: yaml
  label: SkyWatch Outputs API
  slug: skywatch-outputs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skywatch/openapi/skywatch-outputs-api-openapi.yml
- filename: skywatch-pipelines-api-openapi.yml
  format: yaml
  label: SkyWatch Pipelines API
  slug: skywatch-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skywatch/openapi/skywatch-pipelines-api-openapi.yml
- filename: skywatch-subscriptions-api-openapi.yml
  format: yaml
  label: SkyWatch Subscriptions API
  slug: skywatch-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skywatch/openapi/skywatch-subscriptions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: skywatch.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: earthcache.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: May 12 19:26:19 2027 GMT
  host: skywatch.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  6 23:59:59 2027 GMT
  host: api-docs.earthcache.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 30 23:59:59 2027 GMT
  host: api.skywatch.co
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SkyWatch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SkyWatch, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: SkyWatch
provider_slug: skywatch
slug: skywatch-domain-security
source_filename: skywatch-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: skywatch.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 12 19:26:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api-docs.earthcache.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  6 23:59:59 2027 GMT\n  hsts: false\n- host: api.skywatch.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 30 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: skywatch.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n- domain: earthcache.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/skywatch/security/skywatch-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Satellite Imagery
- Earth Observation
- Geospatial
- Remote Sensing
- Earth Cache
- Imagery
---
