---
api_specs:
- filename: uneed-best-products-api-openapi.yml
  format: yaml
  label: Uneed Products API
  slug: uneed-best-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uneed-best/openapi/uneed-best-products-api-openapi.yml
- filename: uneed-best-search-api-openapi.yml
  format: yaml
  label: Uneed Search API
  slug: uneed-best-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uneed-best/openapi/uneed-best-search-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: uneed.best
  spf: true
hosts:
- cert_expires: Feb  4 09:59:59 2027 GMT
  host: uneed.best
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Uneed Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Uneed, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Uneed
provider_slug: uneed-best
slug: uneed-best-domain-security
source_filename: uneed-best-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: uneed.best\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 09:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: uneed.best\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/uneed-best/security/uneed-best-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Launchpad
- Community
- SEO
- Tech Tools
---
