---
api_specs:
- filename: reviewflowz-com-account-api-openapi.yml
  format: yaml
  label: ReviewFlowz Account API
  slug: reviewflowz-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reviewflowz-com/openapi/reviewflowz-com-account-api-openapi.yml
- filename: reviewflowz-com-alerts-api-openapi.yml
  format: yaml
  label: ReviewFlowz Alerts API
  slug: reviewflowz-com-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reviewflowz-com/openapi/reviewflowz-com-alerts-api-openapi.yml
- filename: reviewflowz-com-analytics-api-openapi.yml
  format: yaml
  label: ReviewFlowz Analytics API
  slug: reviewflowz-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reviewflowz-com/openapi/reviewflowz-com-analytics-api-openapi.yml
- filename: reviewflowz-com-dimensions-api-openapi.yml
  format: yaml
  label: ReviewFlowz Dimensions API
  slug: reviewflowz-com-dimensions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reviewflowz-com/openapi/reviewflowz-com-dimensions-api-openapi.yml
- filename: reviewflowz-com-organize-api-openapi.yml
  format: yaml
  label: ReviewFlowz Organize API
  slug: reviewflowz-com-organize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reviewflowz-com/openapi/reviewflowz-com-organize-api-openapi.yml
- filename: reviewflowz-com-ratings-api-openapi.yml
  format: yaml
  label: ReviewFlowz Ratings API
  slug: reviewflowz-com-ratings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reviewflowz-com/openapi/reviewflowz-com-ratings-api-openapi.yml
- filename: reviewflowz-com-replies-api-openapi.yml
  format: yaml
  label: ReviewFlowz Replies API
  slug: reviewflowz-com-replies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reviewflowz-com/openapi/reviewflowz-com-replies-api-openapi.yml
- filename: reviewflowz-com-review-requests-api-openapi.yml
  format: yaml
  label: ReviewFlowz Review requests API
  slug: reviewflowz-com-review-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reviewflowz-com/openapi/reviewflowz-com-review-requests-api-openapi.yml
- filename: reviewflowz-com-reviews-api-openapi.yml
  format: yaml
  label: ReviewFlowz Reviews API
  slug: reviewflowz-com-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reviewflowz-com/openapi/reviewflowz-com-reviews-api-openapi.yml
- filename: reviewflowz-com-sources-api-openapi.yml
  format: yaml
  label: ReviewFlowz Sources API
  slug: reviewflowz-com-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reviewflowz-com/openapi/reviewflowz-com-sources-api-openapi.yml
- filename: reviewflowz-com-tools-api-openapi.yml
  format: yaml
  label: ReviewFlowz Tools API
  slug: reviewflowz-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reviewflowz-com/openapi/reviewflowz-com-tools-api-openapi.yml
- filename: reviewflowz-com-webhooks-api-openapi.yml
  format: yaml
  label: ReviewFlowz Webhooks API
  slug: reviewflowz-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reviewflowz-com/openapi/reviewflowz-com-webhooks-api-openapi.yml
- filename: reviewflowz-com-widgets-api-openapi.yml
  format: yaml
  label: ReviewFlowz Widgets API
  slug: reviewflowz-com-widgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reviewflowz-com/openapi/reviewflowz-com-widgets-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: reviewflowz.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Feb 27 09:34:22 2027 GMT
  host: reviewflowz.com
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
- cert_expires: Feb 25 13:16:36 2027 GMT
  host: api.reviewflowz.com
  hsts: false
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
name: ReviewFlowz Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ReviewFlowz, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ReviewFlowz
provider_slug: reviewflowz-com
slug: reviewflowz-com-domain-security
source_filename: reviewflowz-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: reviewflowz.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 09:34:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.reviewflowz.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 13:16:36 2027 GMT\n  hsts: false\ndomains:\n- domain: reviewflowz.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/reviewflowz-com/security/reviewflowz-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Review Management
- AI Replies
- Integration
- Software-as-a-Service
- Multi‑Industry
---
