---
api_specs:
- filename: stay-ai-account-api-openapi.yml
  format: yaml
  label: Stay AI Account API
  slug: stay-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stay-ai/openapi/stay-ai-account-api-openapi.yml
- filename: stay-ai-catalog-api-openapi.yml
  format: yaml
  label: Stay AI Catalog API
  slug: stay-ai-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stay-ai/openapi/stay-ai-catalog-api-openapi.yml
- filename: stay-ai-customer-portal-api-openapi.yml
  format: yaml
  label: Stay AI Customer Portal API
  slug: stay-ai-customer-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stay-ai/openapi/stay-ai-customer-portal-api-openapi.yml
- filename: stay-ai-data-export-api-openapi.yml
  format: yaml
  label: Stay AI Data Export API
  slug: stay-ai-data-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stay-ai/openapi/stay-ai-data-export-api-openapi.yml
- filename: stay-ai-orders-api-openapi.yml
  format: yaml
  label: Stay AI Orders API
  slug: stay-ai-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stay-ai/openapi/stay-ai-orders-api-openapi.yml
- filename: stay-ai-selling-plans-api-openapi.yml
  format: yaml
  label: Stay AI Selling Plans API
  slug: stay-ai-selling-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stay-ai/openapi/stay-ai-selling-plans-api-openapi.yml
- filename: stay-ai-subscriptions-api-openapi.yml
  format: yaml
  label: Stay AI Subscriptions API
  slug: stay-ai-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stay-ai/openapi/stay-ai-subscriptions-api-openapi.yml
- filename: stay-ai-webhooks-api-openapi.yml
  format: yaml
  label: Stay AI Webhooks API
  slug: stay-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stay-ai/openapi/stay-ai-webhooks-api-openapi.yml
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
  domain: stay.ai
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
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: retextion.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 15 20:33:46 2027 GMT
  host: stay.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 09:22:40 2027 GMT
  host: docs.stay.ai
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
- cert_expires: May 11 23:59:59 2027 GMT
  host: api.retextion.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Stay AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Stay AI, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Stay AI
provider_slug: stay-ai
slug: stay-ai-domain-security
source_filename: stay-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stay.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 20:33:46 2027 GMT\n  hsts: false\n- host: docs.stay.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 09:22:40 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.retextion.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 11 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: stay.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n- domain: retextion.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stay-ai/security/stay-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Subscription
- Retention
- Churn
- Shopify
- E-Commerce
- Direct to Consumer
---
