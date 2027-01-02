---
api_specs:
- filename: intelligems-create-custom-event-api-openapi.yml
  format: yaml
  label: Intelligems Create Custom Event API
  slug: intelligems-create-custom-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intelligems/openapi/intelligems-create-custom-event-api-openapi.yml
- filename: intelligems-create-experience-api-openapi.yml
  format: yaml
  label: Intelligems Create Experience API
  slug: intelligems-create-experience-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intelligems/openapi/intelligems-create-experience-api-openapi.yml
- filename: intelligems-fetch-experience-data-api-openapi.yml
  format: yaml
  label: Intelligems Fetch Experience Data API
  slug: intelligems-fetch-experience-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intelligems/openapi/intelligems-fetch-experience-data-api-openapi.yml
- filename: intelligems-fetch-experience-list-api-openapi.yml
  format: yaml
  label: Intelligems Fetch Experience List API
  slug: intelligems-fetch-experience-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intelligems/openapi/intelligems-fetch-experience-list-api-openapi.yml
- filename: intelligems-fetch-sitewide-analytics-api-openapi.yml
  format: yaml
  label: Intelligems Fetch Sitewide Analytics API
  slug: intelligems-fetch-sitewide-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intelligems/openapi/intelligems-fetch-sitewide-analytics-api-openapi.yml
- filename: intelligems-get-experience-export-api-openapi.yml
  format: yaml
  label: Intelligems Get Experience Export API
  slug: intelligems-get-experience-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intelligems/openapi/intelligems-get-experience-export-api-openapi.yml
- filename: intelligems-get-holiday-benchmark-data-api-openapi.yml
  format: yaml
  label: Intelligems Get Holiday Benchmark Data API
  slug: intelligems-get-holiday-benchmark-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intelligems/openapi/intelligems-get-holiday-benchmark-data-api-openapi.yml
- filename: intelligems-perform-experience-action-api-openapi.yml
  format: yaml
  label: Intelligems Perform Experience Action API
  slug: intelligems-perform-experience-action-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intelligems/openapi/intelligems-perform-experience-action-api-openapi.yml
- filename: intelligems-update-experience-api-openapi.yml
  format: yaml
  label: Intelligems Update Experience API
  slug: intelligems-update-experience-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/intelligems/openapi/intelligems-update-experience-api-openapi.yml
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
  domain: intelligems.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - openai
hosts:
- cert_expires: Jan 19 03:54:19 2027 GMT
  host: intelligems.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 06:29:25 2027 GMT
  host: docs.intelligems.io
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
- cert_expires: Mar  6 19:18:30 2027 GMT
  host: ai.intelligems.io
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
name: Intelligems Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Intelligems, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Intelligems
provider_slug: intelligems
slug: intelligems-domain-security
source_filename: intelligems-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: intelligems.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 03:54:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.intelligems.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 06:29:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: ai.intelligems.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 19:18:30 2027 GMT\n  hsts: null\ndomains:\n- domain: intelligems.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/intelligems/security/intelligems-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- A/B Testing
- E-Commerce
- Pricing
- Personalization
- Conversion Rate Optimization
- Shopify
- Analytics
- Experimentation
- MCP
- Webhook
- Profit Optimization
---
