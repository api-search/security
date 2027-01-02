---
api_specs:
- filename: newscatcher-aggregationcount-api-openapi.yml
  format: yaml
  label: Newscatcher AggregationCount API
  slug: newscatcher-aggregationcount-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newscatcher/openapi/newscatcher-aggregationcount-api-openapi.yml
- filename: newscatcher-authors-api-openapi.yml
  format: yaml
  label: Newscatcher Authors API
  slug: newscatcher-authors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newscatcher/openapi/newscatcher-authors-api-openapi.yml
- filename: newscatcher-breakingnews-api-openapi.yml
  format: yaml
  label: Newscatcher BreakingNews API
  slug: newscatcher-breakingnews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newscatcher/openapi/newscatcher-breakingnews-api-openapi.yml
- filename: newscatcher-datasets-api-openapi.yml
  format: yaml
  label: Newscatcher Datasets API
  slug: newscatcher-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newscatcher/openapi/newscatcher-datasets-api-openapi.yml
- filename: newscatcher-entities-api-openapi.yml
  format: yaml
  label: Newscatcher Entities API
  slug: newscatcher-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newscatcher/openapi/newscatcher-entities-api-openapi.yml
- filename: newscatcher-jobs-api-openapi.yml
  format: yaml
  label: Newscatcher Jobs API
  slug: newscatcher-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newscatcher/openapi/newscatcher-jobs-api-openapi.yml
- filename: newscatcher-latestheadlines-api-openapi.yml
  format: yaml
  label: Newscatcher LatestHeadlines API
  slug: newscatcher-latestheadlines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newscatcher/openapi/newscatcher-latestheadlines-api-openapi.yml
- filename: newscatcher-meta-api-openapi.yml
  format: yaml
  label: Newscatcher Meta API
  slug: newscatcher-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newscatcher/openapi/newscatcher-meta-api-openapi.yml
- filename: newscatcher-monitors-api-openapi.yml
  format: yaml
  label: Newscatcher Monitors API
  slug: newscatcher-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newscatcher/openapi/newscatcher-monitors-api-openapi.yml
- filename: newscatcher-projects-api-openapi.yml
  format: yaml
  label: Newscatcher Projects API
  slug: newscatcher-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newscatcher/openapi/newscatcher-projects-api-openapi.yml
- filename: newscatcher-search-api-openapi.yml
  format: yaml
  label: Newscatcher Search API
  slug: newscatcher-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newscatcher/openapi/newscatcher-search-api-openapi.yml
- filename: newscatcher-searchby-api-openapi.yml
  format: yaml
  label: Newscatcher SearchBy API
  slug: newscatcher-searchby-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newscatcher/openapi/newscatcher-searchby-api-openapi.yml
- filename: newscatcher-searchbylink-api-openapi.yml
  format: yaml
  label: Newscatcher SearchByLink API
  slug: newscatcher-searchbylink-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newscatcher/openapi/newscatcher-searchbylink-api-openapi.yml
- filename: newscatcher-sources-api-openapi.yml
  format: yaml
  label: Newscatcher Sources API
  slug: newscatcher-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newscatcher/openapi/newscatcher-sources-api-openapi.yml
- filename: newscatcher-subscription-api-openapi.yml
  format: yaml
  label: Newscatcher Subscription API
  slug: newscatcher-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newscatcher/openapi/newscatcher-subscription-api-openapi.yml
- filename: newscatcher-webhooks-api-openapi.yml
  format: yaml
  label: Newscatcher Webhooks API
  slug: newscatcher-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newscatcher/openapi/newscatcher-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: newscatcherapi.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
hosts:
- cert_expires: Feb  8 19:04:56 2027 GMT
  host: www.newscatcherapi.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  2 15:44:31 2027 GMT
  host: v3-api.newscatcherapi.com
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
- cert_expires: Feb 15 16:26:13 2027 GMT
  host: catchall.newscatcherapi.com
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
name: Newscatcher Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Newscatcher, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Newscatcher
provider_slug: newscatcher
slug: newscatcher-domain-security
source_filename: newscatcher-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.newscatcherapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 19:04:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: v3-api.newscatcherapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 15:44:31 2027 GMT\n  hsts: null\n- host: catchall.newscatcherapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 16:26:13 2027 GMT\n  hsts: null\ndomains:\n- domain: newscatcherapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/newscatcher/security/newscatcher-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- News
- Search
- Natural Language Processing
- Sentiment Analysis
- Entity Extraction
- Clustering
- Media Intelligence
- Financial Intelligence
- Artificial Intelligence
- Enterprise
---
