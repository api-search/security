---
api_specs:
- filename: socialync-io-analytics-api-openapi.yml
  format: yaml
  label: Socialync Analytics API
  slug: socialync-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialync-io/openapi/socialync-io-analytics-api-openapi.yml
- filename: socialync-io-connections-api-openapi.yml
  format: yaml
  label: Socialync Connections API
  slug: socialync-io-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialync-io/openapi/socialync-io-connections-api-openapi.yml
- filename: socialync-io-drafts-api-openapi.yml
  format: yaml
  label: Socialync Drafts API
  slug: socialync-io-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialync-io/openapi/socialync-io-drafts-api-openapi.yml
- filename: socialync-io-me-api-openapi.yml
  format: yaml
  label: Socialync Me API
  slug: socialync-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialync-io/openapi/socialync-io-me-api-openapi.yml
- filename: socialync-io-media-api-openapi.yml
  format: yaml
  label: Socialync Media API
  slug: socialync-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialync-io/openapi/socialync-io-media-api-openapi.yml
- filename: socialync-io-posts-api-openapi.yml
  format: yaml
  label: Socialync Posts API
  slug: socialync-io-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialync-io/openapi/socialync-io-posts-api-openapi.yml
- filename: socialync-io-profiles-api-openapi.yml
  format: yaml
  label: Socialync Profiles API
  slug: socialync-io-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/socialync-io/openapi/socialync-io-profiles-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "sectigo.com"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: socialync.io
  spf: true
hosts:
- cert_expires: Dec 28 06:05:38 2026 GMT
  host: socialync.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Socialync Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Socialync, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Socialync
provider_slug: socialync-io
slug: socialync-io-domain-security
source_filename: socialync-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: socialync.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 28 06:05:38 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: socialync.io\n  dnssec: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/socialync-io/security/socialync-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Social Media
- Automation
- Scheduling
- Artificial Intelligence
- Marketing
---
