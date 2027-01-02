---
api_specs:
- filename: green-screens-ai-prediction-api-openapi.yml
  format: yaml
  label: Green Screens AI Prediction API
  slug: green-screens-ai-prediction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/green-screens-ai/openapi/green-screens-ai-prediction-api-openapi.yml
- filename: green-screens-ai-auth-api-openapi.yml
  format: yaml
  label: Green Screens AI Auth API
  slug: green-screens-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/green-screens-ai/openapi/green-screens-ai-auth-api-openapi.yml
- filename: green-screens-ai-analytics-api-openapi.yml
  format: yaml
  label: Green Screens AI Analytics API
  slug: green-screens-ai-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/green-screens-ai/openapi/green-screens-ai-analytics-api-openapi.yml
- filename: green-screens-ai-bids-api-openapi.yml
  format: yaml
  label: Green Screens AI Bids API
  slug: green-screens-ai-bids-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/green-screens-ai/openapi/green-screens-ai-bids-api-openapi.yml
- filename: green-screens-ai-history-api-openapi.yml
  format: yaml
  label: Green Screens AI History API
  slug: green-screens-ai-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/green-screens-ai/openapi/green-screens-ai-history-api-openapi.yml
- filename: green-screens-ai-pricing-api-openapi.yml
  format: yaml
  label: Green Screens AI Pricing API
  slug: green-screens-ai-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/green-screens-ai/openapi/green-screens-ai-pricing-api-openapi.yml
- filename: green-screens-ai-quotes-api-openapi.yml
  format: yaml
  label: Green Screens AI Quotes API
  slug: green-screens-ai-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/green-screens-ai/openapi/green-screens-ai-quotes-api-openapi.yml
- filename: green-screens-ai-tms-api-openapi.yml
  format: yaml
  label: Green Screens AI TMS API
  slug: green-screens-ai-tms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/green-screens-ai/openapi/green-screens-ai-tms-api-openapi.yml
- filename: green-screens-ai-market-intelligence-api-openapi.yml
  format: yaml
  label: Green Screens AI Market Intelligence API
  slug: green-screens-ai-market-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/green-screens-ai/openapi/green-screens-ai-market-intelligence-api-openapi.yml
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
  domain: triumph.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - globalsign
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: greenscreens.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - miro
  - notion
hosts:
- cert_expires: Jan 28 14:33:52 2027 GMT
  host: triumph.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 11 23:59:59 2027 GMT
  host: connect.greenscreens.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 11 23:59:59 2027 GMT
  host: api.greenscreens.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Green Screens AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Green Screens AI, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Green Screens AI
provider_slug: green-screens-ai
slug: green-screens-ai-domain-security
source_filename: green-screens-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: triumph.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 14:33:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: connect.greenscreens.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.greenscreens.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: triumph.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - globalsign\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n- domain: greenscreens.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - miro\n  - notion\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/green-screens-ai/security/green-screens-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Freight
- Logistics
- Machine Learning
- Pricing
- Transportation
---
