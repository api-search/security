---
api_specs:
- filename: perception-to-brains-api-openapi.yml
  format: yaml
  label: Perception Brains API
  slug: perception-to-brains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perception-to/openapi/perception-to-brains-api-openapi.yml
- filename: perception-to-channel-volume-api-openapi.yml
  format: yaml
  label: Perception Channel Volume API
  slug: perception-to-channel-volume-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perception-to/openapi/perception-to-channel-volume-api-openapi.yml
- filename: perception-to-cohorts-api-openapi.yml
  format: yaml
  label: Perception Cohorts API
  slug: perception-to-cohorts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perception-to/openapi/perception-to-cohorts-api-openapi.yml
- filename: perception-to-evadometer-api-openapi.yml
  format: yaml
  label: Perception Evadometer API
  slug: perception-to-evadometer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perception-to/openapi/perception-to-evadometer-api-openapi.yml
- filename: perception-to-fear-greed-index-api-openapi.yml
  format: yaml
  label: Perception Fear Greed Index API
  slug: perception-to-fear-greed-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perception-to/openapi/perception-to-fear-greed-index-api-openapi.yml
- filename: perception-to-feed-api-openapi.yml
  format: yaml
  label: Perception Feed API
  slug: perception-to-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perception-to/openapi/perception-to-feed-api-openapi.yml
- filename: perception-to-grouped-data-api-openapi.yml
  format: yaml
  label: Perception Grouped Data API
  slug: perception-to-grouped-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perception-to/openapi/perception-to-grouped-data-api-openapi.yml
- filename: perception-to-health-api-openapi.yml
  format: yaml
  label: Perception Health API
  slug: perception-to-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perception-to/openapi/perception-to-health-api-openapi.yml
- filename: perception-to-index-api-openapi.yml
  format: yaml
  label: Perception Index API
  slug: perception-to-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perception-to/openapi/perception-to-index-api-openapi.yml
- filename: perception-to-indices-api-openapi.yml
  format: yaml
  label: Perception Indices API
  slug: perception-to-indices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perception-to/openapi/perception-to-indices-api-openapi.yml
- filename: perception-to-intelligence-api-openapi.yml
  format: yaml
  label: Perception Intelligence API
  slug: perception-to-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perception-to/openapi/perception-to-intelligence-api-openapi.yml
- filename: perception-to-sentiment-metrics-api-openapi.yml
  format: yaml
  label: Perception Sentiment Metrics API
  slug: perception-to-sentiment-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perception-to/openapi/perception-to-sentiment-metrics-api-openapi.yml
- filename: perception-to-spaces-api-openapi.yml
  format: yaml
  label: Perception Spaces API
  slug: perception-to-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perception-to/openapi/perception-to-spaces-api-openapi.yml
- filename: perception-to-transparency-index-api-openapi.yml
  format: yaml
  label: Perception Transparency Index API
  slug: perception-to-transparency-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perception-to/openapi/perception-to-transparency-index-api-openapi.yml
- filename: perception-to-trends-api-openapi.yml
  format: yaml
  label: Perception Trends API
  slug: perception-to-trends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perception-to/openapi/perception-to-trends-api-openapi.yml
- filename: perception-to-workflow-runs-api-openapi.yml
  format: yaml
  label: Perception Workflow Runs API
  slug: perception-to-workflow-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perception-to/openapi/perception-to-workflow-runs-api-openapi.yml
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
  domain: perception.to
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Mar  1 05:54:47 2027 GMT
  host: perception.to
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
- cert_expires: Mar  1 08:52:20 2027 GMT
  host: api.perception.to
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Perception Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Perception, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Perception
provider_slug: perception-to
slug: perception-to-domain-security
source_filename: perception-to-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: perception.to\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 05:54:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.perception.to\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 08:52:20 2027 GMT\n  hsts: null\ndomains:\n- domain: perception.to\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/perception-to/security/perception-to-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Digital Assets
- Research
- Finance
- Strategy
- Advisory
---
