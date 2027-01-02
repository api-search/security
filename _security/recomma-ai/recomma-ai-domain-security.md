---
api_specs:
- filename: recomma-ai-action-api-openapi.yml
  format: yaml
  label: Recomma Action API
  slug: recomma-ai-action-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recomma-ai/openapi/recomma-ai-action-api-openapi.yml
- filename: recomma-ai-agent-api-openapi.yml
  format: yaml
  label: Recomma Agent API
  slug: recomma-ai-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recomma-ai/openapi/recomma-ai-agent-api-openapi.yml
- filename: recomma-ai-billing-api-openapi.yml
  format: yaml
  label: Recomma Billing API
  slug: recomma-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recomma-ai/openapi/recomma-ai-billing-api-openapi.yml
- filename: recomma-ai-brand-api-openapi.yml
  format: yaml
  label: Recomma Brand API
  slug: recomma-ai-brand-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recomma-ai/openapi/recomma-ai-brand-api-openapi.yml
- filename: recomma-ai-chat-api-openapi.yml
  format: yaml
  label: Recomma Chat API
  slug: recomma-ai-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recomma-ai/openapi/recomma-ai-chat-api-openapi.yml
- filename: recomma-ai-impact-api-openapi.yml
  format: yaml
  label: Recomma Impact API
  slug: recomma-ai-impact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recomma-ai/openapi/recomma-ai-impact-api-openapi.yml
- filename: recomma-ai-keyword-api-openapi.yml
  format: yaml
  label: Recomma Keyword API
  slug: recomma-ai-keyword-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recomma-ai/openapi/recomma-ai-keyword-api-openapi.yml
- filename: recomma-ai-overview-api-openapi.yml
  format: yaml
  label: Recomma Overview API
  slug: recomma-ai-overview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recomma-ai/openapi/recomma-ai-overview-api-openapi.yml
- filename: recomma-ai-project-api-openapi.yml
  format: yaml
  label: Recomma Project API
  slug: recomma-ai-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recomma-ai/openapi/recomma-ai-project-api-openapi.yml
- filename: recomma-ai-prompt-api-openapi.yml
  format: yaml
  label: Recomma Prompt API
  slug: recomma-ai-prompt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recomma-ai/openapi/recomma-ai-prompt-api-openapi.yml
- filename: recomma-ai-referral-api-openapi.yml
  format: yaml
  label: Recomma Referral API
  slug: recomma-ai-referral-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recomma-ai/openapi/recomma-ai-referral-api-openapi.yml
- filename: recomma-ai-site-api-openapi.yml
  format: yaml
  label: Recomma Site API
  slug: recomma-ai-site-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recomma-ai/openapi/recomma-ai-site-api-openapi.yml
- filename: recomma-ai-source-api-openapi.yml
  format: yaml
  label: Recomma Source API
  slug: recomma-ai-source-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recomma-ai/openapi/recomma-ai-source-api-openapi.yml
- filename: recomma-ai-watch-api-openapi.yml
  format: yaml
  label: Recomma Watch API
  slug: recomma-ai-watch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recomma-ai/openapi/recomma-ai-watch-api-openapi.yml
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
  domain: recomma.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 16:48:55 2027 GMT
  host: recomma.ai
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
- cert_expires: Feb 23 16:48:55 2027 GMT
  host: docs.recomma.ai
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
- cert_expires: Feb 23 16:48:55 2027 GMT
  host: api.recomma.ai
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Recomma Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Recomma, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Recomma
provider_slug: recomma-ai
slug: recomma-ai-domain-security
source_filename: recomma-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: recomma.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 16:48:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.recomma.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 16:48:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.recomma.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 16:48:55 2027 GMT\n  hsts: false\ndomains:\n- domain: recomma.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/recomma-ai/security/recomma-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- AI Search
- Brand Visibility
- SEO
---
