---
api_specs:
- filename: feedback1-ai-accounts-api-openapi.yml
  format: yaml
  label: Feedback1 Accounts API
  slug: feedback1-ai-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedback1-ai/openapi/feedback1-ai-accounts-api-openapi.yml
- filename: feedback1-ai-api-keys-api-openapi.yml
  format: yaml
  label: Feedback1 API Keys API
  slug: feedback1-ai-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedback1-ai/openapi/feedback1-ai-api-keys-api-openapi.yml
- filename: feedback1-ai-banners-public-api-openapi.yml
  format: yaml
  label: Feedback1 Banners Public API
  slug: feedback1-ai-banners-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedback1-ai/openapi/feedback1-ai-banners-public-api-openapi.yml
- filename: feedback1-ai-changelog-api-openapi.yml
  format: yaml
  label: Feedback1 Changelog API
  slug: feedback1-ai-changelog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedback1-ai/openapi/feedback1-ai-changelog-api-openapi.yml
- filename: feedback1-ai-contacts-api-openapi.yml
  format: yaml
  label: Feedback1 Contacts API
  slug: feedback1-ai-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedback1-ai/openapi/feedback1-ai-contacts-api-openapi.yml
- filename: feedback1-ai-deals-api-openapi.yml
  format: yaml
  label: Feedback1 Deals API
  slug: feedback1-ai-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedback1-ai/openapi/feedback1-ai-deals-api-openapi.yml
- filename: feedback1-ai-features-api-openapi.yml
  format: yaml
  label: Feedback1 Features API
  slug: feedback1-ai-features-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedback1-ai/openapi/feedback1-ai-features-api-openapi.yml
- filename: feedback1-ai-feedback-api-openapi.yml
  format: yaml
  label: Feedback1 Feedback API
  slug: feedback1-ai-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedback1-ai/openapi/feedback1-ai-feedback-api-openapi.yml
- filename: feedback1-ai-products-api-openapi.yml
  format: yaml
  label: Feedback1 Products API
  slug: feedback1-ai-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedback1-ai/openapi/feedback1-ai-products-api-openapi.yml
- filename: feedback1-ai-public-forms-api-openapi.yml
  format: yaml
  label: Feedback1 Public Forms API
  slug: feedback1-ai-public-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedback1-ai/openapi/feedback1-ai-public-forms-api-openapi.yml
- filename: feedback1-ai-roadmap-api-openapi.yml
  format: yaml
  label: Feedback1 Roadmap API
  slug: feedback1-ai-roadmap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedback1-ai/openapi/feedback1-ai-roadmap-api-openapi.yml
- filename: feedback1-ai-roadmap-public-api-openapi.yml
  format: yaml
  label: Feedback1 Roadmap Public API
  slug: feedback1-ai-roadmap-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedback1-ai/openapi/feedback1-ai-roadmap-public-api-openapi.yml
- filename: feedback1-ai-userportal-public-api-openapi.yml
  format: yaml
  label: Feedback1 Userportal Public API
  slug: feedback1-ai-userportal-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedback1-ai/openapi/feedback1-ai-userportal-public-api-openapi.yml
- filename: feedback1-ai-webhooks-api-openapi.yml
  format: yaml
  label: Feedback1 Webhooks API
  slug: feedback1-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedback1-ai/openapi/feedback1-ai-webhooks-api-openapi.yml
- filename: feedback1-ai-widgets-public-api-openapi.yml
  format: yaml
  label: Feedback1 Widgets Public API
  slug: feedback1-ai-widgets-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedback1-ai/openapi/feedback1-ai-widgets-public-api-openapi.yml
- filename: feedback1-ai-youtrack-api-openapi.yml
  format: yaml
  label: Feedback1 You Track API
  slug: feedback1-ai-youtrack-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedback1-ai/openapi/feedback1-ai-youtrack-api-openapi.yml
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
  domain: feedback1.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 14 10:15:59 2027 GMT
  host: feedback1.ai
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
- cert_expires: Feb 14 10:15:59 2027 GMT
  host: app.feedback1.ai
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Feedback1 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Feedback1, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Feedback1
provider_slug: feedback1-ai
slug: feedback1-ai-domain-security
source_filename: feedback1-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: feedback1.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 10:15:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.feedback1.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 10:15:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: feedback1.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/feedback1-ai/security/feedback1-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Feedback
- Roadmaps
- Artificial Intelligence
- Software-as-a-Service
- Customer Success
---
