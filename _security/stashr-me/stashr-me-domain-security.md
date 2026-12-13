---
api_specs:
- filename: stashr-me-account-api-openapi.yml
  format: yaml
  label: Stashr Account API
  slug: stashr-me-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stashr-me/openapi/stashr-me-account-api-openapi.yml
- filename: stashr-me-bookmarks-api-openapi.yml
  format: yaml
  label: Stashr Bookmarks API
  slug: stashr-me-bookmarks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stashr-me/openapi/stashr-me-bookmarks-api-openapi.yml
- filename: stashr-me-collections-api-openapi.yml
  format: yaml
  label: Stashr Collections API
  slug: stashr-me-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stashr-me/openapi/stashr-me-collections-api-openapi.yml
- filename: stashr-me-meta-api-openapi.yml
  format: yaml
  label: Stashr Meta API
  slug: stashr-me-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stashr-me/openapi/stashr-me-meta-api-openapi.yml
- filename: stashr-me-search-api-openapi.yml
  format: yaml
  label: Stashr Search API
  slug: stashr-me-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stashr-me/openapi/stashr-me-search-api-openapi.yml
- filename: stashr-me-stats-api-openapi.yml
  format: yaml
  label: Stashr Stats API
  slug: stashr-me-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stashr-me/openapi/stashr-me-stats-api-openapi.yml
- filename: stashr-me-tags-api-openapi.yml
  format: yaml
  label: Stashr Tags API
  slug: stashr-me-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stashr-me/openapi/stashr-me-tags-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: true
  domain: stashr.me
  spf: true
hosts:
- cert_expires: Dec 30 15:04:13 2026 GMT
  host: stashr.me
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Stashr Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Stashr, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Stashr
provider_slug: stashr-me
slug: stashr-me-domain-security
source_filename: stashr-me-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stashr.me\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 30 15:04:13 2026 GMT\n  hsts: false\ndomains:\n- domain: stashr.me\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stashr-me/security/stashr-me-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Bookmark Manager
- Artificial Intelligence
- Social Media
- Browser Extension
---
