---
api_specs:
- filename: xpoz-ai-account-api-openapi.yml
  format: yaml
  label: xpoz-ai Account API
  slug: xpoz-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xpoz-ai/openapi/xpoz-ai-account-api-openapi.yml
- filename: xpoz-ai-billing-api-openapi.yml
  format: yaml
  label: xpoz-ai Billing API
  slug: xpoz-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xpoz-ai/openapi/xpoz-ai-billing-api-openapi.yml
- filename: xpoz-ai-crawl-settings-api-openapi.yml
  format: yaml
  label: xpoz-ai Crawl Settings API
  slug: xpoz-ai-crawl-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xpoz-ai/openapi/xpoz-ai-crawl-settings-api-openapi.yml
- filename: xpoz-ai-instagram-live-api-openapi.yml
  format: yaml
  label: xpoz-ai Instagram (live) API
  slug: xpoz-ai-instagram-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xpoz-ai/openapi/xpoz-ai-instagram-live-api-openapi.yml
- filename: xpoz-ai-operations-api-openapi.yml
  format: yaml
  label: xpoz-ai Operations API
  slug: xpoz-ai-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xpoz-ai/openapi/xpoz-ai-operations-api-openapi.yml
- filename: xpoz-ai-platform-api-openapi.yml
  format: yaml
  label: xpoz-ai Platform API
  slug: xpoz-ai-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xpoz-ai/openapi/xpoz-ai-platform-api-openapi.yml
- filename: xpoz-ai-reddit-live-api-openapi.yml
  format: yaml
  label: xpoz-ai Reddit (live) API
  slug: xpoz-ai-reddit-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xpoz-ai/openapi/xpoz-ai-reddit-live-api-openapi.yml
- filename: xpoz-ai-system-status-api-openapi.yml
  format: yaml
  label: xpoz-ai System Status API
  slug: xpoz-ai-system-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xpoz-ai/openapi/xpoz-ai-system-status-api-openapi.yml
- filename: xpoz-ai-tiktok-live-api-openapi.yml
  format: yaml
  label: xpoz-ai TikTok (live) API
  slug: xpoz-ai-tiktok-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xpoz-ai/openapi/xpoz-ai-tiktok-live-api-openapi.yml
- filename: xpoz-ai-twitter-live-api-openapi.yml
  format: yaml
  label: xpoz-ai Twitter (live) API
  slug: xpoz-ai-twitter-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xpoz-ai/openapi/xpoz-ai-twitter-live-api-openapi.yml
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
  domain: xpoz.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
hosts:
- cert_expires: Mar 23 23:59:59 2027 GMT
  host: www.xpoz.ai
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
- cert_expires: Apr 14 23:59:59 2027 GMT
  host: api.xpoz.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: xpoz-ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for xpoz-ai, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: xpoz-ai
provider_slug: xpoz-ai
slug: xpoz-ai-domain-security
source_filename: xpoz-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.xpoz.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 23 23:59:59 2027 GMT\n  hsts: false\n- host: api.xpoz.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Apr 14 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: xpoz.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xpoz-ai/security/xpoz-ai-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Social Data
- Artificial Intelligence
- Monitoring
- Analytics
- SDK
---
