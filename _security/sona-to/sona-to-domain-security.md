---
api_specs:
- filename: sona-to-account-api-openapi.yml
  format: yaml
  label: sona.to Account API
  slug: sona-to-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sona-to/openapi/sona-to-account-api-openapi.yml
- filename: sona-to-analytics-api-openapi.yml
  format: yaml
  label: sona.to Analytics API
  slug: sona-to-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sona-to/openapi/sona-to-analytics-api-openapi.yml
- filename: sona-to-channels-api-openapi.yml
  format: yaml
  label: sona.to Channels API
  slug: sona-to-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sona-to/openapi/sona-to-channels-api-openapi.yml
- filename: sona-to-files-api-openapi.yml
  format: yaml
  label: sona.to Files API
  slug: sona-to-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sona-to/openapi/sona-to-files-api-openapi.yml
- filename: sona-to-posts-api-openapi.yml
  format: yaml
  label: sona.to Posts API
  slug: sona-to-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sona-to/openapi/sona-to-posts-api-openapi.yml
- filename: sona-to-seo-api-openapi.yml
  format: yaml
  label: sona.to SEO API
  slug: sona-to-seo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sona-to/openapi/sona-to-seo-api-openapi.yml
- filename: sona-to-webhooks-api-openapi.yml
  format: yaml
  label: sona.to Webhooks API
  slug: sona-to-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sona-to/openapi/sona-to-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sona.to
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Jan 28 22:00:49 2027 GMT
  host: sona.to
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: sona.to Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for sona.to, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: sona.to
provider_slug: sona-to
slug: sona-to-domain-security
source_filename: sona-to-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sona.to\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 22:00:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: sona.to\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sona-to/security/sona-to-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Social Media
- Social Media Management
- Scheduling
- SEO
- Rank Tracking
- AI Visibility
- Analytics
- MCP
- Webhook
---
