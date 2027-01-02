---
api_specs:
- filename: ondeck-ai-auth-api-openapi.yml
  format: yaml
  label: OnDeck AI Auth API
  slug: ondeck-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ondeck-ai/openapi/ondeck-ai-auth-api-openapi.yml
- filename: ondeck-ai-collections-api-openapi.yml
  format: yaml
  label: OnDeck AI Collections API
  slug: ondeck-ai-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ondeck-ai/openapi/ondeck-ai-collections-api-openapi.yml
- filename: ondeck-ai-feedback-api-openapi.yml
  format: yaml
  label: OnDeck AI Feedback API
  slug: ondeck-ai-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ondeck-ai/openapi/ondeck-ai-feedback-api-openapi.yml
- filename: ondeck-ai-inputs-api-openapi.yml
  format: yaml
  label: OnDeck AI Inputs API
  slug: ondeck-ai-inputs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ondeck-ai/openapi/ondeck-ai-inputs-api-openapi.yml
- filename: ondeck-ai-organizations-api-openapi.yml
  format: yaml
  label: OnDeck AI Organizations API
  slug: ondeck-ai-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ondeck-ai/openapi/ondeck-ai-organizations-api-openapi.yml
- filename: ondeck-ai-projects-api-openapi.yml
  format: yaml
  label: OnDeck AI Projects API
  slug: ondeck-ai-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ondeck-ai/openapi/ondeck-ai-projects-api-openapi.yml
- filename: ondeck-ai-queries-api-openapi.yml
  format: yaml
  label: OnDeck AI Queries API
  slug: ondeck-ai-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ondeck-ai/openapi/ondeck-ai-queries-api-openapi.yml
- filename: ondeck-ai-users-api-openapi.yml
  format: yaml
  label: OnDeck AI Users API
  slug: ondeck-ai-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ondeck-ai/openapi/ondeck-ai-users-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ondeckai.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Jul  7 00:08:02 2027 GMT
  host: www.ondeckai.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: OnDeck AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OnDeck AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: OnDeck AI
provider_slug: ondeck-ai
slug: ondeck-ai-domain-security
source_filename: ondeck-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ondeckai.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  7 00:08:02 2027 GMT\n  hsts: false\ndomains:\n- domain: ondeckai.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ondeck-ai/security/ondeck-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Computer Vision
- Video Analysis
- Artificial Intelligence
- Visual Intelligence
- Machine Learning
- Defence
---
