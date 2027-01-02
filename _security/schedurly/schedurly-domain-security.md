---
api_specs:
- filename: schedurly-account-api-openapi.yml
  format: yaml
  label: Schedurly Account API
  slug: schedurly-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedurly/openapi/schedurly-account-api-openapi.yml
- filename: schedurly-channels-api-openapi.yml
  format: yaml
  label: Schedurly Channels API
  slug: schedurly-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedurly/openapi/schedurly-channels-api-openapi.yml
- filename: schedurly-media-api-openapi.yml
  format: yaml
  label: Schedurly Media API
  slug: schedurly-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedurly/openapi/schedurly-media-api-openapi.yml
- filename: schedurly-posts-api-openapi.yml
  format: yaml
  label: Schedurly Posts API
  slug: schedurly-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedurly/openapi/schedurly-posts-api-openapi.yml
- filename: schedurly-webhooks-api-openapi.yml
  format: yaml
  label: Schedurly Webhooks API
  slug: schedurly-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedurly/openapi/schedurly-webhooks-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: schedurly.com
  spf: true
hosts:
- cert_expires: Jan 17 22:22:27 2027 GMT
  host: schedurly.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Schedurly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Schedurly, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Schedurly
provider_slug: schedurly
slug: schedurly-domain-security
source_filename: schedurly-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: schedurly.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 22:22:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: schedurly.com\n  dnssec: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/schedurly/security/schedurly-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Social Media Scheduling
- AI Agents
- Marketing Automation
- Multi-Platform Publishing
- REST API
- Integration
- Agency Tools
---
