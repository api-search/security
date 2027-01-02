---
api_specs:
- filename: posteverywhere-ai-accounts-api-openapi.yml
  format: yaml
  label: PostEverywhere Accounts API
  slug: posteverywhere-ai-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/posteverywhere-ai/openapi/posteverywhere-ai-accounts-api-openapi.yml
- filename: posteverywhere-ai-ai-api-openapi.yml
  format: yaml
  label: PostEverywhere AI API
  slug: posteverywhere-ai-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/posteverywhere-ai/openapi/posteverywhere-ai-ai-api-openapi.yml
- filename: posteverywhere-ai-analytics-api-openapi.yml
  format: yaml
  label: PostEverywhere Analytics API
  slug: posteverywhere-ai-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/posteverywhere-ai/openapi/posteverywhere-ai-analytics-api-openapi.yml
- filename: posteverywhere-ai-auth-api-openapi.yml
  format: yaml
  label: PostEverywhere Auth API
  slug: posteverywhere-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/posteverywhere-ai/openapi/posteverywhere-ai-auth-api-openapi.yml
- filename: posteverywhere-ai-campaigns-api-openapi.yml
  format: yaml
  label: PostEverywhere Campaigns API
  slug: posteverywhere-ai-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/posteverywhere-ai/openapi/posteverywhere-ai-campaigns-api-openapi.yml
- filename: posteverywhere-ai-introspection-api-openapi.yml
  format: yaml
  label: PostEverywhere Introspection API
  slug: posteverywhere-ai-introspection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/posteverywhere-ai/openapi/posteverywhere-ai-introspection-api-openapi.yml
- filename: posteverywhere-ai-media-api-openapi.yml
  format: yaml
  label: PostEverywhere Media API
  slug: posteverywhere-ai-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/posteverywhere-ai/openapi/posteverywhere-ai-media-api-openapi.yml
- filename: posteverywhere-ai-platform-rules-api-openapi.yml
  format: yaml
  label: PostEverywhere Platform Rules API
  slug: posteverywhere-ai-platform-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/posteverywhere-ai/openapi/posteverywhere-ai-platform-rules-api-openapi.yml
- filename: posteverywhere-ai-posts-api-openapi.yml
  format: yaml
  label: PostEverywhere Posts API
  slug: posteverywhere-ai-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/posteverywhere-ai/openapi/posteverywhere-ai-posts-api-openapi.yml
- filename: posteverywhere-ai-webhooks-api-openapi.yml
  format: yaml
  label: PostEverywhere Webhooks API
  slug: posteverywhere-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/posteverywhere-ai/openapi/posteverywhere-ai-webhooks-api-openapi.yml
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
  domain: posteverywhere.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  1 19:05:40 2027 GMT
  host: posteverywhere.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 15:48:32 2027 GMT
  host: app.posteverywhere.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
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
name: PostEverywhere Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PostEverywhere, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: PostEverywhere
provider_slug: posteverywhere-ai
slug: posteverywhere-ai-domain-security
source_filename: posteverywhere-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: posteverywhere.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 19:05:40 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.posteverywhere.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 15:48:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: posteverywhere.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/posteverywhere-ai/security/posteverywhere-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Social Media
- Artificial Intelligence
- Automation
- Marketing
- Scheduling
---
