---
api_specs:
- filename: pactflow-ai-api-openapi.yml
  format: yaml
  label: PactFlow AI API
  slug: pactflow-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pactflow/openapi/pactflow-ai-api-openapi.yml
- filename: pactflow-drift-api-openapi.yml
  format: yaml
  label: PactFlow Drift API
  slug: pactflow-drift-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pactflow/openapi/pactflow-drift-api-openapi.yml
- filename: pactflow-orders-api-openapi.yml
  format: yaml
  label: PactFlow Orders API
  slug: pactflow-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pactflow/openapi/pactflow-orders-api-openapi.yml
- filename: pactflow-pact-foundation-api-openapi.yml
  format: yaml
  label: PactFlow Pact Foundation API
  slug: pactflow-pact-foundation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pactflow/openapi/pactflow-pact-foundation-api-openapi.yml
- filename: pactflow-pacts-api-openapi.yml
  format: yaml
  label: PactFlow Pacts API
  slug: pactflow-pacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pactflow/openapi/pactflow-pacts-api-openapi.yml
- filename: pactflow-product-api-openapi.yml
  format: yaml
  label: PactFlow Product API
  slug: pactflow-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pactflow/openapi/pactflow-product-api-openapi.yml
- filename: pactflow-products-api-openapi.yml
  format: yaml
  label: PactFlow Products API
  slug: pactflow-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pactflow/openapi/pactflow-products-api-openapi.yml
- filename: pactflow-test-api-openapi.yml
  format: yaml
  label: PactFlow Test API
  slug: pactflow-test-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pactflow/openapi/pactflow-test-api-openapi.yml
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
  domain: pactflow.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: smartbear.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - miro
  - openai
  - stripe
  - twilio
hosts:
- cert_expires: Jan 31 23:59:59 2027 GMT
  host: pactflow.io
  hsts: true
  hsts_max_age: 10368000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jan 30 17:09:30 2027 GMT
  host: support.smartbear.com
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
- cert_expires: Jun  8 09:02:21 2027 GMT
  host: download.pactflow.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: PactFlow Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PactFlow, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: PactFlow
provider_slug: pactflow
slug: pactflow-domain-security
source_filename: pactflow-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pactflow.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 31 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 10368000\n- host: support.smartbear.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 17:09:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: download.pactflow.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  8 09:02:21 2027 GMT\n  hsts: null\ndomains:\n- domain: pactflow.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: smartbear.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - miro\n  - openai\n  - stripe\n  - twilio\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pactflow/security/pactflow-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Company
- API Testing
- Contract Testing
- Microservices
- CI/CD
---
