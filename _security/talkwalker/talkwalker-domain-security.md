---
api_specs:
- filename: talkwalker-image-api-api-openapi.yml
  format: yaml
  label: Talkwalker Image API
  slug: talkwalker-image-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkwalker/openapi/talkwalker-image-api-api-openapi.yml
- filename: talkwalker-modify-documents-api-api-openapi.yml
  format: yaml
  label: Talkwalker Modify documents API
  slug: talkwalker-modify-documents-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkwalker/openapi/talkwalker-modify-documents-api-api-openapi.yml
- filename: talkwalker-resources-api-api-openapi.yml
  format: yaml
  label: Talkwalker Resources API
  slug: talkwalker-resources-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkwalker/openapi/talkwalker-resources-api-api-openapi.yml
- filename: talkwalker-search-api-api-openapi.yml
  format: yaml
  label: Talkwalker Search API
  slug: talkwalker-search-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkwalker/openapi/talkwalker-search-api-api-openapi.yml
- filename: talkwalker-search-api-histogram-api-api-openapi.yml
  format: yaml
  label: Talkwalker Search API > Histogram API
  slug: talkwalker-search-api-histogram-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkwalker/openapi/talkwalker-search-api-histogram-api-api-openapi.yml
- filename: talkwalker-source-panels-api-api-openapi.yml
  format: yaml
  label: Talkwalker Source panels API
  slug: talkwalker-source-panels-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkwalker/openapi/talkwalker-source-panels-api-api-openapi.yml
- filename: talkwalker-status-api-api-openapi.yml
  format: yaml
  label: Talkwalker Status API
  slug: talkwalker-status-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkwalker/openapi/talkwalker-status-api-api-openapi.yml
- filename: talkwalker-streaming-api-api-openapi.yml
  format: yaml
  label: Talkwalker Streaming API
  slug: talkwalker-streaming-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkwalker/openapi/talkwalker-streaming-api-api-openapi.yml
- filename: talkwalker-streaming-api-collector-api-api-openapi.yml
  format: yaml
  label: Talkwalker Streaming API > Collector API
  slug: talkwalker-streaming-api-collector-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkwalker/openapi/talkwalker-streaming-api-collector-api-api-openapi.yml
- filename: talkwalker-streaming-api-task-api-api-openapi.yml
  format: yaml
  label: Talkwalker Streaming API > Task API
  slug: talkwalker-streaming-api-task-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkwalker/openapi/talkwalker-streaming-api-task-api-api-openapi.yml
- filename: talkwalker-summary-api-api-openapi.yml
  format: yaml
  label: Talkwalker Summary API
  slug: talkwalker-summary-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkwalker/openapi/talkwalker-summary-api-api-openapi.yml
- filename: talkwalker-topic-api-api-openapi.yml
  format: yaml
  label: Talkwalker Topic API
  slug: talkwalker-topic-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/talkwalker/openapi/talkwalker-topic-api-api-openapi.yml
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
  domain: talkwalker.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - docusign
  - google
  - microsoft
hosts:
- cert_expires: Feb 23 12:01:09 2027 GMT
  host: www.talkwalker.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  7 23:59:59 2027 GMT
  host: developer.talkwalker.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 20 15:53:33 2027 GMT
  host: api.talkwalker.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Talkwalker Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Talkwalker, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Talkwalker
provider_slug: talkwalker
slug: talkwalker-domain-security
source_filename: talkwalker-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.talkwalker.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 12:01:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.talkwalker.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  7 23:59:59 2027 GMT\n  hsts: false\n- host: api.talkwalker.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 20 15:53:33 2027 GMT\n  hsts: null\ndomains:\n- domain: talkwalker.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - docusign\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/talkwalker/security/talkwalker-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Social Media Analytics
- Social Listening
- Brand Monitoring
- Sentiment Analysis
- Media Monitoring
- Campaign Analytics
---
