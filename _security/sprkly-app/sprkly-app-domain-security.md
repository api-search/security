---
api_specs:
- filename: sprkly-app-connections-api-openapi.yml
  format: yaml
  label: Sprkly Connections API
  slug: sprkly-app-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sprkly-app/openapi/sprkly-app-connections-api-openapi.yml
- filename: sprkly-app-health-api-openapi.yml
  format: yaml
  label: Sprkly Health API
  slug: sprkly-app-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sprkly-app/openapi/sprkly-app-health-api-openapi.yml
- filename: sprkly-app-me-api-openapi.yml
  format: yaml
  label: Sprkly Me API
  slug: sprkly-app-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sprkly-app/openapi/sprkly-app-me-api-openapi.yml
- filename: sprkly-app-media-api-openapi.yml
  format: yaml
  label: Sprkly Media API
  slug: sprkly-app-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sprkly-app/openapi/sprkly-app-media-api-openapi.yml
- filename: sprkly-app-posts-api-openapi.yml
  format: yaml
  label: Sprkly Posts API
  slug: sprkly-app-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sprkly-app/openapi/sprkly-app-posts-api-openapi.yml
- filename: sprkly-app-publish-api-openapi.yml
  format: yaml
  label: Sprkly Publish API
  slug: sprkly-app-publish-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sprkly-app/openapi/sprkly-app-publish-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: sprkly.app
  spf: true
hosts:
- cert_expires: Jan 14 21:14:22 2027 GMT
  host: sprkly.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sprkly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sprkly, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Sprkly
provider_slug: sprkly-app
slug: sprkly-app-domain-security
source_filename: sprkly-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sprkly.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 14 21:14:22 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: sprkly.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sprkly-app/security/sprkly-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Social Media
- Automation
- Artificial Intelligence
- Marketing
- Software-as-a-Service
---
