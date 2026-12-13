---
api_specs:
- filename: post-bridge-com-analytics-api-openapi.yml
  format: yaml
  label: Post Bridge Analytics API
  slug: post-bridge-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/post-bridge-com/openapi/post-bridge-com-analytics-api-openapi.yml
- filename: post-bridge-com-media-api-openapi.yml
  format: yaml
  label: Post Bridge Media API
  slug: post-bridge-com-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/post-bridge-com/openapi/post-bridge-com-media-api-openapi.yml
- filename: post-bridge-com-post-results-api-openapi.yml
  format: yaml
  label: Post Bridge Post Results API
  slug: post-bridge-com-post-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/post-bridge-com/openapi/post-bridge-com-post-results-api-openapi.yml
- filename: post-bridge-com-posts-api-openapi.yml
  format: yaml
  label: Post Bridge Posts API
  slug: post-bridge-com-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/post-bridge-com/openapi/post-bridge-com-posts-api-openapi.yml
- filename: post-bridge-com-social-accounts-api-openapi.yml
  format: yaml
  label: Post Bridge Social Accounts API
  slug: post-bridge-com-social-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/post-bridge-com/openapi/post-bridge-com-social-accounts-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: post-bridge.com
  spf: true
hosts:
- cert_expires: Jan  6 12:05:45 2027 GMT
  host: post-bridge.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Post Bridge Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Post Bridge, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Post Bridge
provider_slug: post-bridge-com
slug: post-bridge-com-domain-security
source_filename: post-bridge-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: post-bridge.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  6 12:05:45 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: post-bridge.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/post-bridge-com/security/post-bridge-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Social Media
- Scheduling
- Marketing
- Artificial Intelligence
- Automation
---
