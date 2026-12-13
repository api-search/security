---
api_specs:
- filename: usepostify-com-analytics-api-openapi.yml
  format: yaml
  label: Postify Analytics API
  slug: usepostify-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepostify-com/openapi/usepostify-com-analytics-api-openapi.yml
- filename: usepostify-com-channels-api-openapi.yml
  format: yaml
  label: Postify Channels API
  slug: usepostify-com-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepostify-com/openapi/usepostify-com-channels-api-openapi.yml
- filename: usepostify-com-media-api-openapi.yml
  format: yaml
  label: Postify Media API
  slug: usepostify-com-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepostify-com/openapi/usepostify-com-media-api-openapi.yml
- filename: usepostify-com-posts-api-openapi.yml
  format: yaml
  label: Postify Posts API
  slug: usepostify-com-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepostify-com/openapi/usepostify-com-posts-api-openapi.yml
- filename: usepostify-com-usage-api-openapi.yml
  format: yaml
  label: Postify Usage API
  slug: usepostify-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepostify-com/openapi/usepostify-com-usage-api-openapi.yml
- filename: usepostify-com-webhooks-api-openapi.yml
  format: yaml
  label: Postify Webhooks API
  slug: usepostify-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepostify-com/openapi/usepostify-com-webhooks-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: usepostify.com
  spf: true
hosts:
- cert_expires: Feb 20 21:42:18 2027 GMT
  host: usepostify.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Postify Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Postify, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Postify
provider_slug: usepostify-com
slug: usepostify-com-domain-security
source_filename: usepostify-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: usepostify.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 21:42:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: usepostify.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/usepostify-com/security/usepostify-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Social Media Scheduler
- AI Copilot
- Content Management
- Analytics
- Integration
---
