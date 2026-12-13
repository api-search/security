---
api_specs:
- filename: searchstack-dev-openapi-generated.yml
  format: yaml
  label: Search Stack API
  slug: searchstack-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/searchstack-dev/openapi/_ae-authored/searchstack-dev-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: searchstack.dev
  spf: true
hosts:
- cert_expires: May  2 23:59:59 2027 GMT
  host: searchstack.dev
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Search Stack Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Search Stack, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Search Stack
provider_slug: searchstack-dev
slug: searchstack-dev-domain-security
source_filename: searchstack-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: searchstack.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  2 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: searchstack.dev\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/searchstack-dev/security/searchstack-dev-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Search
- Data
- Platform
---
