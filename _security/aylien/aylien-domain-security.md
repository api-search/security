---
api_specs:
- filename: aylien-absa-api-openapi.yml
  format: yaml
  label: AYLIEN Absa API
  slug: aylien-absa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aylien/openapi/aylien-absa-api-openapi.yml
- filename: aylien-autocomplete-api-openapi.yml
  format: yaml
  label: AYLIEN Autocomplete API
  slug: aylien-autocomplete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aylien/openapi/aylien-autocomplete-api-openapi.yml
- filename: aylien-classify-api-openapi.yml
  format: yaml
  label: AYLIEN Classify API
  slug: aylien-classify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aylien/openapi/aylien-classify-api-openapi.yml
- filename: aylien-cluster-api-openapi.yml
  format: yaml
  label: AYLIEN Cluster API
  slug: aylien-cluster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aylien/openapi/aylien-cluster-api-openapi.yml
- filename: aylien-concepts-api-openapi.yml
  format: yaml
  label: AYLIEN Concepts API
  slug: aylien-concepts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aylien/openapi/aylien-concepts-api-openapi.yml
- filename: aylien-elsa-api-openapi.yml
  format: yaml
  label: AYLIEN Elsa API
  slug: aylien-elsa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aylien/openapi/aylien-elsa-api-openapi.yml
- filename: aylien-entities-api-openapi.yml
  format: yaml
  label: AYLIEN Entities API
  slug: aylien-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aylien/openapi/aylien-entities-api-openapi.yml
- filename: aylien-extract-api-openapi.yml
  format: yaml
  label: AYLIEN Extract API
  slug: aylien-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aylien/openapi/aylien-extract-api-openapi.yml
- filename: aylien-hashtags-api-openapi.yml
  format: yaml
  label: AYLIEN Hashtags API
  slug: aylien-hashtags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aylien/openapi/aylien-hashtags-api-openapi.yml
- filename: aylien-histogram-api-openapi.yml
  format: yaml
  label: AYLIEN Histogram API
  slug: aylien-histogram-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aylien/openapi/aylien-histogram-api-openapi.yml
- filename: aylien-language-api-openapi.yml
  format: yaml
  label: AYLIEN Language API
  slug: aylien-language-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aylien/openapi/aylien-language-api-openapi.yml
- filename: aylien-related-story-api-openapi.yml
  format: yaml
  label: AYLIEN Related Story API
  slug: aylien-related-story-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aylien/openapi/aylien-related-story-api-openapi.yml
- filename: aylien-sentiment-api-openapi.yml
  format: yaml
  label: AYLIEN Sentiment API
  slug: aylien-sentiment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aylien/openapi/aylien-sentiment-api-openapi.yml
- filename: aylien-story-api-openapi.yml
  format: yaml
  label: AYLIEN Story API
  slug: aylien-story-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aylien/openapi/aylien-story-api-openapi.yml
- filename: aylien-summarize-api-openapi.yml
  format: yaml
  label: AYLIEN Summarize API
  slug: aylien-summarize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aylien/openapi/aylien-summarize-api-openapi.yml
- filename: aylien-time-series-api-openapi.yml
  format: yaml
  label: AYLIEN Time Series API
  slug: aylien-time-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aylien/openapi/aylien-time-series-api-openapi.yml
- filename: aylien-trends-api-openapi.yml
  format: yaml
  label: AYLIEN Trends API
  slug: aylien-trends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aylien/openapi/aylien-trends-api-openapi.yml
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
  domain: aylien.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: aylien.com
  https: false
  https_record:
    present: false
- host: api.aylien.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: AYLIEN Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AYLIEN, probed live across 2 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: AYLIEN
provider_slug: aylien
slug: aylien-domain-security
source_filename: aylien-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aylien.com\n  https_record:\n    present: false\n  https: false\n- host: api.aylien.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: aylien.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aylien/security/aylien-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- News Intelligence
- Text Analysis
- Natural Language Processing
- Sentiment Analysis
- Entity Recognition
- News API
- Article Extraction
- Summarization
- Concept Detection
---
